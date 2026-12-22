This Privacy Policy explains what data EMCVoteparty ("the Bot") collects, uses, and stores.

1. Data We Do NOT Collect

The Bot uses minimal Discord intents (default intents only) and does not collect, store, or process:

Discord message content
Usernames, Discord user IDs, email addresses, or profile information
Server (guild) names, channel contents, or member lists
Any data from direct messages or voice channels
2. Data Collected Automatically

To calculate recent voting pace and improve future prediction accuracy, the Bot periodically queries the public EarthMC API and logs strictly non-personal, server-level statistics locally:

UTC Timestamp of the API check
Remaining Votes (voteParty.numRemaining)
Online Player Count (stats.numOnlinePlayers)
3. How Data Is Used
Live Predictions: Recent vote counts are kept temporarily in memory to calculate the current voting rate for /vp responses.
Model Improvement: Logged server-level CSV data is used solely to retrain and evaluate the Bot's VoteParty prediction model.
No Third-Party Sharing: No data is sold, rented, or shared with third parties, advertisers, or analytics services.
4. Data Retention & Deletion

Because no personal or Discord user data is collected or stored, there is no user profile data to retain or delete. If a server removes the Bot, no server-specific records remain.

5. Security

Bot tokens and API keys are stored as environment variables and are never exposed to users. Logged data consists exclusively of anonymized aggregate server counters.

6. Changes to This Policy

This Privacy Policy may be updated periodically. Updates will be posted alongside the Bot's documentation with a revised effective date.

7. Contact

For privacy-related questions or requests, contact: vit.myrza@gmail.com.
