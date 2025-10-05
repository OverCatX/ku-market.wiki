## What went well
* Students can successfully post items with full details including title, description, price, category, and multiple photos.
* Catalog and item detail pages are fully responsive across devices and load smoothly.
* Skeleton loaders and empty states improve perceived performance and overall user experience.
* The new search, filter, and sorting features make browsing items significantly faster and more intuitive.
* CI/CD pipelines were successfully integrated, ensuring consistent build and deployment across environments.
## What went wrong
* Image uploads occasionally failed due to unsupported formats or large file sizes.
* Some validation errors on the item posting form were not clearly displayed to users.
* Minor issues in pagination state management caused inconsistent results after filtering or sorting.
## What could be improved
* Implement a more reliable image upload mechanism, including file type and size checks before submission.
* Improve form validation UX with inline feedback and clearer error messaging.
* Refactor frontend filter and pagination logic to maintain consistent states across navigation.
* Expand test coverage for upload, validation, and filter flows to reduce regression risks.
## Commit to improving the next sprint 
* Focus on improving image upload reliability and error feedback.
* Polish form validation experience for smoother posting workflow.
* Optimize frontend state management for search and filter persistence.
* Strengthen automated test suites and CI/CD checks to ensure release stability.