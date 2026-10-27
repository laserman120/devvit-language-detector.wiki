## This page features older changelogs, no longer listed in the [App Repository](https://developers.reddit.com/apps/language-detector).

- 0.00.23
    - Improved detection accuracy overall.
    - Added setting for ignored words.
    - Added setting to ignore code blocks and inline code.
    - Added setting to increase minimum word count for a complete scan
        - By default the system will only let tinyld perform a check if 2 or more words are present.
        - To reduce the chance for false positives further this setting can be enabled.

- 0.00.22
    - Improved detection accuracy with a focus on short text.

- 0.00.21
    - Added {{PermaLink}} Wildcard to Link to the removed or filtered item.
    - Wildcard {{LangName}} is now also supported in removal notifications.
    - Further improved detection accuracy.

- 0.00.20
    - Adjusted detection thresholds
    - Added Modmail as a notification method.
    - Fixed incorrect wildcard for username.
    - Added update notification system.
    - Fixed missing languages in the detection system.

- 0.00.17
    - Switched from Franc-min to [tinyld](https://www.npmjs.com/package/tinyld?activeTab=readme).
    - Added additional fallbacks and detection systems.
    - Adjusted detection thresholds
        - The changes increased the detection accuracy by ~20% with a massive reduction in false positives.

- 0.00.13
    - Added Custom Whitelist setting.
    - Adjusted internal Whitelist.
    - Improved Text cleanup before detection.

- 0.00.11
    - Updated Word Whitelist to include GIF and IMAGE

- 0.00.10
    - Public Release

- 0.00.07
    - Initial Release