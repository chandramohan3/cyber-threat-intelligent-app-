# Testing Guide - Dev Nexus

## Testing Strategy

### Test Pyramid
```
        /\
       /E2E\
      /------\
     /Integration\
    /--------------\
   /  Unit Tests    \
  /------------------\
```

## Manual Testing Checklist

### Authentication Tests
- [ ] User registration with valid data
- [ ] User registration with invalid data
- [ ] Login with correct credentials
- [ ] Login with incorrect credentials
- [ ] Password reset flow
- [ ] Session persistence
- [ ] Automatic logout after inactivity
- [ ] Two-factor authentication (if enabled)

### Role-Based Access Control
- [ ] Admin can access all features
- [ ] Analyst can create threats and incidents
- [ ] Viewer has read-only access
- [ ] Unauthorized routes redirect to login
- [ ] Role changes reflect immediately

### Threat Intelligence Features
- [ ] View threat feed
- [ ] Filter threats by severity
- [ ] Search threats
- [ ] Real-time threat updates
- [ ] View threat details
- [ ] AI threat analysis generation
- [ ] IOC list display
- [ ] Related threats section

### Incident Management
- [ ] Create new incident
- [ ] Assign incident to team member
- [ ] Update incident status
- [ ] Add comments to incident
- [ ] Upload attachments
- [ ] Real-time comment updates
- [ ] View incident timeline
- [ ] Filter incidents by status

### Dark Web Monitoring
- [ ] Add monitoring keywords
- [ ] Remove keywords
- [ ] View recent mentions
- [ ] Credibility score display
- [ ] Threat level badges
- [ ] Create alert from mention

### Threat Map
- [ ] Configure Mapbox token
- [ ] View global threat distribution
- [ ] Click threat markers
- [ ] View location details
- [ ] Top threat origins list
- [ ] Map controls (zoom, pan)

### Team Management
- [ ] View team members
- [ ] Invite new member
- [ ] Update user roles (admin only)
- [ ] View activity logs
- [ ] Role permissions matrix

### Analytics
- [ ] Threat trends chart
- [ ] Attack vectors distribution
- [ ] Geographic threat map
- [ ] Date range selector
- [ ] Export reports

### Vulnerabilities
- [ ] Create vulnerability scan
- [ ] View scan history
- [ ] View scan details
- [ ] Scan status updates

### PWA Features
- [ ] Install app prompt
- [ ] Offline mode functionality
- [ ] Push notification permission
- [ ] Test notifications
- [ ] Service worker registration
- [ ] Cached data access offline

### UI/UX Tests
- [ ] Responsive design (mobile, tablet, desktop)
- [ ] Dark mode toggle
- [ ] Loading states
- [ ] Error messages
- [ ] Success toasts
- [ ] Form validation
- [ ] Accessibility (keyboard navigation)
- [ ] Screen reader compatibility

## Security Testing

### OWASP Top 10 Checks
- [ ] SQL Injection (via Supabase client)
- [ ] XSS Prevention (input sanitization)
- [ ] CSRF Protection (Supabase handles)
- [ ] Insecure Direct Object References
- [ ] Security Misconfiguration
- [ ] Sensitive Data Exposure
- [ ] Missing Access Controls
- [ ] Cross-Site Request Forgery
- [ ] Using Components with Known Vulnerabilities
- [ ] Insufficient Logging & Monitoring

### RLS Policy Testing
```sql
-- Test as Admin
-- Should succeed
INSERT INTO threats (title, severity, description, category) 
VALUES ('Test Threat', 'high', 'Test', 'malware');

-- Test as Viewer
-- Should fail
INSERT INTO threats (title, severity, description, category) 
VALUES ('Test Threat', 'high', 'Test', 'malware');

-- Test cross-organization access
-- Should not see other org's data
SELECT * FROM incidents WHERE organization_id != (
  SELECT organization_id FROM profiles WHERE id = auth.uid()
);
```

### Authentication Security
- [ ] Password strength requirements
- [ ] Leaked password detection
- [ ] Session timeout
- [ ] JWT token validation
- [ ] Refresh token rotation
- [ ] Concurrent session handling

## Performance Testing

### Lighthouse Audit Targets
- **Performance**: > 90
- **Accessibility**: > 95
- **Best Practices**: > 95
- **SEO**: > 90
- **PWA**: All checks passing

### Key Metrics
- **First Contentful Paint (FCP)**: < 1.8s
- **Largest Contentful Paint (LCP)**: < 2.5s
- **Time to Interactive (TTI)**: < 3.8s
- **Total Blocking Time (TBT)**: < 200ms
- **Cumulative Layout Shift (CLS)**: < 0.1

### Load Testing Scenarios
1. **Concurrent Users**: 100 users browsing threats
2. **Data Volume**: 10,000 threats in database
3. **Real-time Updates**: 50 concurrent WebSocket connections
4. **File Uploads**: 10 simultaneous 5MB file uploads
5. **API Requests**: 1000 requests per minute

## Browser Compatibility

### Desktop Browsers
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)

### Mobile Browsers
- [ ] Chrome Mobile
- [ ] Safari iOS
- [ ] Firefox Mobile
- [ ] Samsung Internet

## Test Data Setup

### Creating Test Users
```javascript
// Admin user
Email: admin@devnexus.test
Password: AdminTest123!
Role: admin

// Analyst user
Email: analyst@devnexus.test
Password: AnalystTest123!
Role: analyst

// Viewer user
Email: viewer@devnexus.test
Password: ViewerTest123!
Role: viewer
```

### Sample Threat Data
```sql
-- Insert sample threats
INSERT INTO threats (title, severity, category, description, source, confidence_score) VALUES
('SQL Injection Vulnerability', 'critical', 'vulnerability', 'Critical SQL injection in login form', 'Security Research', 95),
('Ransomware Campaign', 'high', 'malware', 'New ransomware targeting healthcare', 'Threat Intel Feed', 87),
('Phishing Attack', 'medium', 'phishing', 'Email phishing campaign', 'User Report', 72);
```

## Regression Testing

### Critical User Flows
1. **New User Onboarding**
   - Register → Verify Email → Login → Dashboard
   
2. **Threat Response**
   - View Threat → Analyze → Create Incident → Assign → Resolve
   
3. **Team Collaboration**
   - Invite Member → Assign Role → Share Incident → Comment → Resolve
   
4. **Report Generation**
   - Select Date Range → View Analytics → Export PDF

## Error Scenarios

### Network Errors
- [ ] Offline mode activation
- [ ] Connection loss during request
- [ ] Slow network simulation
- [ ] WebSocket disconnection

### Edge Cases
- [ ] Empty data states
- [ ] Maximum data limits
- [ ] Invalid date ranges
- [ ] Malformed URLs
- [ ] Special characters in input
- [ ] Unicode handling

## Automated Testing (Future)

### Unit Tests (Jest)
```javascript
// Example: Test threat filtering
describe('ThreatFilters', () => {
  test('filters threats by severity', () => {
    const threats = [
      { id: 1, severity: 'critical' },
      { id: 2, severity: 'low' }
    ];
    const filtered = filterBySeverity(threats, 'critical');
    expect(filtered).toHaveLength(1);
    expect(filtered[0].id).toBe(1);
  });
});
```

### Integration Tests (React Testing Library)
```javascript
// Example: Test incident creation
test('creates new incident', async () => {
  render(<CreateIncidentDialog />);
  
  await userEvent.type(screen.getByLabelText('Title'), 'Test Incident');
  await userEvent.selectOptions(screen.getByLabelText('Priority'), 'high');
  await userEvent.click(screen.getByText('Create'));
  
  await waitFor(() => {
    expect(screen.getByText('Incident created')).toBeInTheDocument();
  });
});
```

### E2E Tests (Cypress)
```javascript
// Example: E2E threat viewing
describe('Threat Management', () => {
  it('displays threat details', () => {
    cy.login('analyst@test.com', 'password');
    cy.visit('/threats');
    cy.get('[data-testid="threat-card"]').first().click();
    cy.url().should('include', '/threats/');
    cy.get('[data-testid="threat-title"]').should('be.visible');
  });
});
```

## Bug Reporting Template

```markdown
### Bug Report

**Title**: [Brief description]

**Priority**: Critical / High / Medium / Low

**Environment**:
- Browser: [Chrome 120]
- OS: [Windows 11]
- Device: [Desktop]

**Steps to Reproduce**:
1. Navigate to...
2. Click on...
3. Enter...

**Expected Behavior**:
[What should happen]

**Actual Behavior**:
[What actually happens]

**Screenshots**:
[Attach if applicable]

**Console Errors**:
```
[Copy any errors]
```

**Additional Context**:
[Any other relevant information]
```

## Test Coverage Goals

- **Unit Tests**: > 80% code coverage
- **Integration Tests**: All critical user flows
- **E2E Tests**: Complete user journeys
- **Security Tests**: All OWASP Top 10
- **Performance Tests**: All pages < 3s load time
- **Accessibility**: WCAG 2.1 AA compliance

## Continuous Testing

### Pre-commit Checks
- Linting (ESLint)
- Type checking (TypeScript)
- Format checking (Prettier)

### Pre-deploy Checks
- Build success
- Security audit
- Lighthouse CI
- Link checker

## Resources

- [React Testing Library](https://testing-library.com/react)
- [Cypress Documentation](https://docs.cypress.io)
- [Jest Documentation](https://jestjs.io)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
