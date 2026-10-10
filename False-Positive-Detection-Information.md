# Information regarding false positive detection

## False Positive Detection is an opt-in system. It is disabled by default!

The app includes the setting **"Help Improve the App (False Positive Collection)"**.

This is a system designed to detect possible false positives, which are then sent to the app developer for review.

## How it works:

- When the app takes action on an item (Report/Filter/Remove) it will remember this action for 7 days.

- **If a moderator approves the item again within these 7 days**, the system will then mark it as a possible false positive.

- Once per week it will then check each item again, if they are still public and approved it will take the text of each item and sends it as a modmail to the developer.

## Regarding Privacy:

* This system is unable to be used **in private subreddits**. Only subreddit which are set to **public** can take part in this system.

* Every post or comment is double checked before sending. **If a post has been removed again it will skip sending the text.**

* Only the text and the allowed languages of the subreddit are sent.
    * It does **not** include the author of individual messages
    * It does **not** include the subreddit the messages were posted on.
    * It does **not** include any post or comment ids.
    * It does **not** include any images or videos.
    * It **only** includes the text itself.
    * It **can** include links to external sources, like youtube, if these are used within the text.

## How the data is used:

Every report is first checked **manually** to verify if the messages are indeed false positives. 

These false positives are added to the apps test data, a collection of different messages in different languages used to benchmark the accuracy of the app. 

Not every false positive can be added to the test data, some messages will feature too much or nearly complete overlap between two languages, making accurate detection impossible, these will still be used to improve overall detection, but cannot be included in the test data.

Every release is tested against this data, if it has a false positive in the "High Accuracy" setting it will not be published.

This system helps in slowly improving the accuracy of the app further, reducing false positives and increasing accuracy.

## Transparency:

The complete test data is included in the Git Hub repository and can be found [here](https://github.com/laserman120/devvit-language-detector/blob/main/tests/cases.json)

You can run the benchmark yourself by running `npm run test`.
The exact settings used in the benchmark are defined in [run.ts](https://github.com/laserman120/devvit-language-detector/blob/main/tests/run.ts)
