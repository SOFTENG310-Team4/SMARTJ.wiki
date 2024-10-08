## Security and Vulnerabilities

### Known Vulnerabilities and Mitigations

As of our current release, we are aware of several vulnerabilities introduced through our dependency on `react-scripts@5.0.1`. It's important to note that these vulnerabilities are not directly in our codebase but are inherited from this dependency.

1. **nth-check: Regular Expression Denial of Service (ReDoS)** <br/>
<img src="https://github.com/user-attachments/assets/55fa20d4-b53f-4dee-8b49-369d3138dc02" alt="nth-check vulnerability" width="600"> <br/>
   - Description: This vulnerability could potentially allow an attacker to cause a denial of service by providing a carefully crafted input that exploits the regular expression parsing.

2. **inflight: Missing Release of Resource after Effective Lifetime** <br/>
<img src="https://github.com/user-attachments/assets/19cc52c0-5b97-4aff-aec0-6960947914f2" alt="inflight vulnerability" width="600"> <br/>
   - Description: This vulnerability relates to resource management and could potentially lead to resource leaks.

3. **serialize-javascript: Cross-site Scripting (XSS)**<br/>
<img src="https://github.com/user-attachments/assets/7b0aa6b3-d407-44c6-b1a7-6d519e339eca" alt="serialize-javascript vulnerability" width="600"> <br/>
   - Description: This vulnerability could potentially allow an attacker to inject malicious scripts into web pages viewed by other users.

4. **postcss: Improper Input Validation**<br/>
<img src="https://github.com/user-attachments/assets/93d406cf-9477-4fa1-a458-e1900cb60284" alt="postcss vulnerability" width="600"> <br/>
   - Description: This vulnerability relates to inadequate validation of input, which could potentially lead to unexpected behavior or security issues.

#### Current Situation and Future Plans

These vulnerabilities are introduced through our dependency on `react-scripts@5.0.1`. Unfortunately, we are currently unable to address these vulnerabilities directly due to the following reasons:

1. `react-scripts` is a core dependency for Create React App projects, and updating or replacing it can be complex and potentially break the application.
2. The latest version of `react-scripts` (5.0.1) was released in 2022, and there have been no updates since then to address these vulnerabilities.

We are actively monitoring the situation and considering the following future improvements:

1. Regularly checking for updates to `react-scripts` and updating as soon as a new version addressing these vulnerabilities is released.
2. Investigating alternatives to Create React App that might offer more up-to-date dependencies and better security, such as Next.js or manually configuring Webpack.

We understand the importance of security and are committed to addressing these vulnerabilities as soon as feasible solutions become available.

### Known Bugs
Sometimes a user is created by MongoDB malformed, leading to analytics being initialised into an array instead of an object. This causes issues for the performance chart as it is reading the session data incorrectly from the user's analytics.

A current workaround is thus:
1. Delete the token in localStorage for a login
2. Delete the malformed user from the MongoDB database (recommended to use MongoDB Compass)
3. Re-register the user

### Reporting Security Issues

While we appreciate security consciousness, at this stage of our project, we are not actively seeking reports of additional security issues. Our focus is on addressing the known vulnerabilities mentioned above and delivering the core functionality of SMARTJ.

However, if you believe you have discovered a critical security issue that poses an immediate threat to user data or system integrity, please contact our team at team4smartj@gmail.com. Please do not disclose potential vulnerabilities publicly until we have had a chance to review and address them.

For all other concerns or suggestions related to security, we encourage you to open a regular issue using our issue template system on GitHub. This allows us to track and prioritize all project-related matters, including potential security enhancements, in one place.