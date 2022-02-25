## Organization for Frontend Components:
- `Root`
    - `App`

## If not logged in:
- `/` 
    - `SplashContent`
        - `NavLinks` including login, signup and inspirations
        - `SocialLinks`
        - `SwitchingButtons`
- `/login`
    - `LoginForm`

## Either:
- `/users/:userId`
    - `UserProfile`
    - `UserInfo`
    - `FollowInfo`
- `/pins/:pinId`
    - `PinDetails`
- `/boards/:boardId`
    - `BoardDetails`

        
## If logged in:
- `/`(exact)
    - Redirects to `/home`
- `/home`
    - `PinsIndex`

## Modals:
- `signup`
- `settings`
- `profileDetails`
