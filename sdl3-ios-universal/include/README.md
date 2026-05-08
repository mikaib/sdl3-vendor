# SDL3 Headers for iOS

These headers are organized in a standard structure for cross-platform consistency.

## Usage in Cross-Platform Code

For cross-platform code that needs to compile on multiple platforms (Windows, macOS, iOS, Android),
include these headers as follows:

```c
#include <SDL.h>
```

## Integration with Xcode

1. Add this include directory to your Header Search Paths
2. Link against the SDL3 XCFramework

## Alternative Usage for iOS-only Code

For iOS-only code, you can also use the framework-style includes:

```objc
#import <SDL3/SDL.h>
```

Both approaches will work, but the first is recommended for cross-platform consistency.
