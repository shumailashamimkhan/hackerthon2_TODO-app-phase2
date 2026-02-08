Auth Skill -
---
name: auth-system
description: Build secure authentication systems with signup, signin, password hashing, JWT tokens, and Better Auth integration.
---

# Authentication System Design

## Instructions

1. **Authentication flows**
   - User signup with validated inputs
   - User signin with credential verification
   - Secure logout and session handling

2. **Password hashing**
   - Hash passwords using bcrypt or argon2
   - Never store plaintext passwords
   - Use proper salting and cost factors

3. **JWT token handling**
   - Generate JWT tokens on successful signin
   - Include user ID and role claims
   - Configure token expiration and refresh strategy

4. **Better Auth integration**
   - Configure Better Auth with the database
   - Enable email/password authentication
   - Optionally support OAuth providers
   - Integrate JWT lifecycle with Better Auth

## Best Practices
- Enforce strong password rules
- Validate and sanitize all inputs
- Use HTTPS for all authentication routes
- Store JWTs in httpOnly, secure cookies
- Apply rate limiting on auth endpoints
- Centralize authentication logic

## Example Structure

### Signup
```ts
import bcrypt from "bcrypt";

const hashedPassword = await bcrypt.hash(password, 12);

await db.user.create({
  email,
  password: hashedPassword,
});
