(These are notes from the Slack channel.)

Desired features:
* Parity with last year's app.
* Limit of one account per seamonkey
  * Have THO give the server a list of account IDs/passwords?
    * THO probably doesn't have the time to deal with this
  * Give THO 2000 unique cards to put in swag bags with IDs/passwords?
    * THO probably doesn't have the time to deal with this
  * Somehow derive it from the barcode number on the room cards?
    * Can they be validated?
    * Probably too easily worked around (get a new key card).
* Multiple personalities per account
* Moderation
  * > The key things that I know are going to be needed is the ability to block users, a method of reporting problematic content, ability of moderators to hide problem tweets and the ability to ban users who seriously violate the code of conduct. Those things then lead to other questions, such as how we keep users to a single account, who will moderate, and how we refer problem tweets to home office for further action if necessary.
* Banning of entire accounts
  * Removes posts? Makes account read-only?
* Forums
* Crypto?

Architecture
* Move to WebSocket for communication with server.
  * Needs server-side support.
  * In the meantime, abstract out communications so we can use either the current server with polling or a future server with websockets.
* Experiment with using Flutter.
  * Potential problems: Can't update app while on the ship.

