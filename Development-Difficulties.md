# Report on Development Difficulties - Ritmo Giornaliero

## 1. Clerk Integration Issues

### Problem Description

A significant challenge was encountered while attempting to integrate Clerk, our chosen authentication service, with the backend of our habit tracking application. The primary issue stemmed from a technology mismatch between Clerk's API and our backend stack.

### Technical Details

- **Frontend Stack**: React with Vite
- **Backend Stack**: Java Spring Boot
- **Authentication Service**: Clerk
- **Database**: PostgreSQL

### Attempted Solution

Initially, we spent considerable time attempting to adapt Clerk to work with our Java Spring Boot backend. This involved:

1. Exploring Clerk's documentation for Java integration options.
2. Attempting to use Clerk's REST API endpoints directly from our backend.
3. Investigating potential middleware or adapters that could bridge Clerk with Spring Security.

### Challenges Faced

1. **API Incompatibility**: Clerk's primary support is geared towards JavaScript-based backends (Node.js, Express), making direct integration with Java Spring Boot challenging.

2. **Token Verification**: Difficulties in verifying Clerk's JWTs (JSON Web Tokens) on the Spring Boot side due to differences in token structure and signing algorithms.

3. **Session Management**: Inconsistencies between Clerk's session handling and Spring Security's session management led to synchronization issues.

4. **Documentation Gaps**: Limited resources and examples for integrating Clerk with Java-based backends.

### Implemented Alternative Solution

After unsuccessful attempts to directly integrate Clerk, we adopted an alternative approach:

1. **User Authentication Flow**:
   - User authenticates through Clerk on the frontend.
   - Upon successful authentication, a POST request is made to our backend with the user data.

2. **Backend User Management**:
   - Implemented a control mechanism in the backend to prevent duplicate users with the same ID.
   - Created a custom user entity in our PostgreSQL database to store necessary user information.

3. **Session Handling**:
   - Utilize Spring Security to manage sessions on the backend based on the authenticated user data received from the frontend.

4. **API Security**:
   - Implement JWT-based authentication for subsequent requests from the frontend to the backend.

### Code Snippet (Pseudo-code)

```java
@RestController
public class AuthController {

    @Autowired
    private UserService userService;

    @PostMapping("/auth/login")
    public ResponseEntity<?> authenticateUser(@RequestBody ClerkUserData clerkUserData) {
        if (userService.existsById(clerkUserData.getId())) {
            User user = userService.getById(clerkUserData.getId());
            // Update user info if needed
        } else {
            User newUser = new User(clerkUserData);
            userService.save(newUser);
        }
        
        // Generate JWT token
        String token = jwtTokenProvider.generateToken(clerkUserData.getId());
        
        return ResponseEntity.ok(new AuthResponse(token));
    }
}
```

### Next Steps

1. **Robust User Management**: Enhance the user control mechanism to handle edge cases and potential race conditions.

2. **Habit Management Integration**: Proceed with implementing actions for habits, ensuring proper authorization checks using the new authentication system.

3. **Security Audit**: Conduct a thorough security audit of the new authentication flow to ensure it meets best practices and doesn't introduce vulnerabilities.

4. **Performance Testing**: Assess the performance impact of the new authentication process, especially for high user loads.

5. **Documentation**: Update project documentation to reflect the new authentication flow and any API changes.

## Conclusion

While the Clerk integration posed significant challenges due to technology mismatches, the alternative solution provides a workable path forward. It allows us to leverage Clerk's user-friendly authentication on the frontend while maintaining control over user data and sessions on our backend. This approach, while requiring additional development effort, offers greater flexibility and aligns better with our existing backend architecture.