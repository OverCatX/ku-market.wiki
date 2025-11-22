## What went well
* Review & Rating System: Verified-purchase badges, rate limiting, anti-abuse checks, and duplicate prevention collectively improved review authenticity and overall quality.
* Activity Logging & Security: Centralized admin logs now track user/seller/admin actions, payment events, and login/logout (IP + timestamps), supported by security enhancements such as rate limiting middleware, Helmet headers, environment variable validation, and improved authentication logging.
* Pagination & Performance: Server-side pagination across admin/seller/buyer pages—combined with MongoDB .lean() queries, React memoization, and optimized builds—significantly reduced load times, improved responsiveness, and lowered resource usage.
* Payment System Enhancements: Stripe Elements + PaymentIntent delivered a secure, customizable checkout with complete payment audit logs and validated delivery workflow integration.
* UI/UX Improvements: A brighter, more consistent theme with clearer typography, improved status badges, Google Maps meetup integration, and full responsive design provided a more intuitive and accessible user experience across devices.

## What went wrong
* Some reviews were blocked due to unclear eligibility or rate-limit messages.
* Activity logs initially missed certain metadata and had inconsistent sorting under pagination.
* Edge-case Stripe errors (e.g., requires_action, canceled) were not handled gracefully in early versions.
* Pagination state occasionally reset after filtering/sorting.
* Certain responsive layouts and theme consistency required repeated refinement.
