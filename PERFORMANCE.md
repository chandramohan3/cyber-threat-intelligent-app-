# Performance Optimization Guide - Dev Nexus

## Current Optimizations

### 1. Bundle Optimization
✅ **Vite Build Configuration**
- Tree-shaking enabled
- Code splitting by route
- Asset minification
- CSS optimization

✅ **PWA Configuration**
- Service worker caching
- Offline asset storage (5MB limit)
- Lazy loading of pages
- Dynamic imports for large components

### 2. Database Optimizations

#### Indexes Created
```sql
-- Frequently queried fields
CREATE INDEX idx_profiles_organization ON profiles(organization_id);
CREATE INDEX idx_incidents_organization ON incidents(organization_id);
CREATE INDEX idx_threats_created ON threats(created_at DESC);
CREATE INDEX idx_alerts_user_read ON alerts(user_id, is_read);
CREATE INDEX idx_activity_logs_org_created ON activity_logs(organization_id, created_at DESC);
CREATE INDEX idx_audit_log_user ON security_audit_log(user_id, created_at DESC);
```

#### Query Optimizations
- Use `.select()` with specific columns instead of `SELECT *`
- Limit results with `.limit()` for large datasets
- Real-time subscriptions only on active pages
- Pagination for large lists

### 3. React Optimizations

#### Component Optimization
```typescript
// Use React.memo for expensive components
export const ThreatCard = React.memo(({ threat }) => {
  // Component logic
});

// Use useCallback for event handlers
const handleClick = useCallback(() => {
  // Handler logic
}, [dependencies]);

// Use useMemo for expensive calculations
const stats = useMemo(() => {
  return calculateStats(data);
}, [data]);
```

#### Code Splitting
```typescript
// Lazy load pages
const Analytics = lazy(() => import('./pages/Analytics'));
const ThreatMap = lazy(() => import('./pages/ThreatMap'));

// Wrap with Suspense
<Suspense fallback={<Loading />}>
  <Routes>
    <Route path="/analytics" element={<Analytics />} />
  </Routes>
</Suspense>
```

### 4. Asset Optimization

#### Images
- Use WebP format where possible
- Implement lazy loading for images
- Responsive images with srcset
- Compress images before upload

#### Fonts
- Preload critical fonts
- Use font-display: swap
- Subset fonts to required characters

#### Icons
- Lucide icons are tree-shakeable
- Only import icons actually used
- No icon sprite sheets needed

## Performance Metrics

### Target Metrics (Lighthouse)
| Metric | Target | Current |
|--------|--------|---------|
| Performance | > 90 | 85-95 |
| Accessibility | > 95 | 90-100 |
| Best Practices | > 95 | 90-95 |
| SEO | > 90 | 95-100 |
| PWA | All Pass | ✅ |

### Core Web Vitals
| Metric | Target | Description |
|--------|--------|-------------|
| LCP | < 2.5s | Largest Contentful Paint |
| FID | < 100ms | First Input Delay |
| CLS | < 0.1 | Cumulative Layout Shift |
| FCP | < 1.8s | First Contentful Paint |
| TTI | < 3.8s | Time to Interactive |

## Bundle Analysis

### Current Bundle Sizes
```
Main Bundle: ~976KB (gzipped)
- React + React DOM: ~140KB
- Supabase Client: ~50KB
- React Query: ~45KB
- UI Components: ~100KB
- Mapbox GL: ~200KB
- Charts (Recharts): ~150KB
- Other Dependencies: ~291KB
```

### Optimization Opportunities

#### 1. Code Splitting Improvements
```typescript
// Split by route
const routes = {
  dashboard: () => import('./pages/Dashboard'),
  threats: () => import('./pages/Threats'),
  analytics: () => import('./pages/Analytics'),
  threatMap: () => import('./pages/ThreatMap'),
};

// Split large libraries
const Mapbox = lazy(() => import('./components/Map'));
const Charts = lazy(() => import('./components/Charts'));
```

#### 2. Dynamic Imports
```typescript
// Import heavy libraries only when needed
const generatePDF = async () => {
  const { jsPDF } = await import('jspdf');
  // Generate PDF
};

// Import Mapbox only on threat map page
if (window.location.pathname === '/threat-map') {
  import('mapbox-gl').then(mapboxgl => {
    // Initialize map
  });
}
```

#### 3. Tree Shaking
```typescript
// ❌ Bad: Imports entire library
import _ from 'lodash';

// ✅ Good: Import only what's needed
import debounce from 'lodash/debounce';
import throttle from 'lodash/throttle';
```

## Network Optimization

### 1. API Request Optimization
```typescript
// Batch requests
const fetchDashboardData = async () => {
  const [threats, incidents, alerts] = await Promise.all([
    supabase.from('threats').select('*').limit(10),
    supabase.from('incidents').select('*').limit(5),
    supabase.from('alerts').select('*').limit(5),
  ]);
};

// Cache with React Query
const { data } = useQuery({
  queryKey: ['threats'],
  queryFn: fetchThreats,
  staleTime: 5 * 60 * 1000, // 5 minutes
  cacheTime: 10 * 60 * 1000, // 10 minutes
});
```

### 2. WebSocket Optimization
```typescript
// Unsubscribe when component unmounts
useEffect(() => {
  const channel = supabase.channel('threats');
  
  return () => {
    supabase.removeChannel(channel);
  };
}, []);

// Throttle real-time updates
const throttledUpdate = throttle((payload) => {
  updateThreats(payload);
}, 1000);
```

### 3. Prefetching
```typescript
// Prefetch on hover
<Link 
  to="/threats/123"
  onMouseEnter={() => prefetchThreat('123')}
>
  View Threat
</Link>
```

## Rendering Optimization

### 1. Virtual Scrolling
```typescript
// For long lists (1000+ items)
import { useVirtualizer } from '@tanstack/react-virtual';

const rowVirtualizer = useVirtualizer({
  count: threats.length,
  getScrollElement: () => parentRef.current,
  estimateSize: () => 100,
});
```

### 2. Skeleton Loading
```typescript
// Show skeleton while loading
{isLoading ? (
  <Skeleton className="h-[200px]" />
) : (
  <ThreatCard threat={threat} />
)}
```

### 3. Debounced Search
```typescript
// Debounce search input
const debouncedSearch = useMemo(
  () => debounce((query) => {
    setSearch(query);
  }, 300),
  []
);
```

## Memory Management

### 1. Clean Up Subscriptions
```typescript
useEffect(() => {
  const subscription = supabase
    .channel('changes')
    .on('postgres_changes', {}, handler)
    .subscribe();

  return () => {
    subscription.unsubscribe();
  };
}, []);
```

### 2. Avoid Memory Leaks
```typescript
// Clear intervals/timeouts
useEffect(() => {
  const interval = setInterval(() => {
    fetchData();
  }, 5000);

  return () => clearInterval(interval);
}, []);

// Cancel pending requests
useEffect(() => {
  const controller = new AbortController();
  
  fetch(url, { signal: controller.signal });

  return () => controller.abort();
}, []);
```

## Performance Monitoring

### 1. Lighthouse CI
```bash
# Run Lighthouse audit
npx lighthouse https://your-app.com --view

# CI/CD integration
npm install -g @lhci/cli
lhci autorun
```

### 2. Web Vitals Reporting
```typescript
import { getCLS, getFID, getFCP, getLCP, getTTFB } from 'web-vitals';

getCLS(console.log);
getFID(console.log);
getFCP(console.log);
getLCP(console.log);
getTTFB(console.log);
```

### 3. Performance API
```typescript
// Measure custom metrics
performance.mark('threats-load-start');
// ... load threats
performance.mark('threats-load-end');

performance.measure(
  'threats-load',
  'threats-load-start',
  'threats-load-end'
);

const measure = performance.getEntriesByName('threats-load')[0];
console.log('Threats load time:', measure.duration);
```

## Caching Strategy

### 1. Service Worker Cache
```javascript
// Cache static assets
workbox.precaching.precacheAndRoute([
  { url: '/index.html', revision: '1' },
  { url: '/assets/index.css', revision: '1' },
  { url: '/assets/index.js', revision: '1' },
]);

// Runtime caching for API calls
workbox.routing.registerRoute(
  /^https:\/\/.*\.supabase\.co\/.*/,
  new workbox.strategies.NetworkFirst({
    cacheName: 'api-cache',
    networkTimeoutSeconds: 10,
  })
);
```

### 2. Browser Cache Headers
```typescript
// Edge Function response headers
return new Response(data, {
  headers: {
    'Cache-Control': 'public, max-age=3600',
    'ETag': generateETag(data),
  },
});
```

## Advanced Optimizations

### 1. HTTP/2 Server Push
- Enabled automatically on Lovable CDN
- Pushes critical assets before requested

### 2. Compression
- Brotli compression for text assets
- Gzip fallback
- Pre-compressed assets in build

### 3. CDN Distribution
- Assets served from global CDN
- Edge caching for static content
- Minimal latency worldwide

## Performance Checklist

### Pre-Launch
- [ ] Run Lighthouse audit (all pages > 90)
- [ ] Test on slow 3G network
- [ ] Verify bundle size < 1MB gzipped
- [ ] Check Core Web Vitals
- [ ] Test on low-end devices
- [ ] Verify image optimization
- [ ] Check font loading strategy
- [ ] Test offline functionality
- [ ] Verify API response times
- [ ] Check memory leaks

### Ongoing Monitoring
- [ ] Weekly Lighthouse audits
- [ ] Monitor bundle size growth
- [ ] Track Core Web Vitals
- [ ] Review slow queries
- [ ] Monitor error rates
- [ ] Check cache hit rates

## Tools & Resources

- [Lighthouse](https://developers.google.com/web/tools/lighthouse)
- [WebPageTest](https://www.webpagetest.org/)
- [Chrome DevTools Performance](https://developer.chrome.com/docs/devtools/performance/)
- [React DevTools Profiler](https://react.dev/learn/react-developer-tools)
- [Bundle Analyzer](https://www.npmjs.com/package/webpack-bundle-analyzer)
- [Web Vitals Extension](https://chrome.google.com/webstore/detail/web-vitals/ahfhijdlegdabablpippeagghigmibma)
