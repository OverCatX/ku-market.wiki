## What went well
* The Review & Rating system works smoothly, allowing users to write, edit, and view reviews with clear rating badges.
* The Report System supports full submission → evidence upload → status tracking for both users and admins.
* The Notification Center reliably shows events from orders, reviews, reports, and admin actions with responsive UI.
* The Order Tracking dashboard is clear and responsive, helping users easily check order statuses and details.
* The Real-time Chat System using Socket.IO delivers instant updates, unread indicators, and stable buyer–seller communication.
* Seller/Admin workflows for item approval and marketplace management operate efficiently with improved UI consistency.
## What went wrong
* Some review actions failed silently when authentication expired, leading to confusion for users.
* Report evidence uploads occasionally timed out or failed due to network or Cloudinary limitations.
* Notification pagination and unread counters sometimes desynchronized across devices.
* Chat threads sometimes duplicated when users opened the chat before the server validated an existing thread.
* Admin report/resolution pages had occasional performance drops under heavy datasets.
## What could be improved
* Add more robust error handling and better fallback messages for review and report submission failures.
* Improve attachment handling (compression, retries, size/type validation) to reduce Cloudinary upload errors.
* Refine notification syncing logic to ensure consistent read/unread states across all devices.
* Strengthen chat thread validation to avoid duplicate thread creation and race conditions.
* Optimize admin report views with caching, pagination, or server-side filters for better scalability.