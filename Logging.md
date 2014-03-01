LOCKSS-O-Matic implements two types of logging, 1) the PLN Monitor and 2) the Event Log.

## PLN Monitor

* Run as console command (e.g. ```php app/console lockssomatic:monitor au 47```) (typically) via a cron job
* Results are stored in database and have GUI reporting tools.

## Event Log

* Logs events in a file, similar to other server-based logs
    * Location is configurable in app/config/LOMSettings.yml
* Can server as an audit trail
* Type of events logged:
    * User events (e.g., logging in, logging out, adding PLNs, content owners, content providers, etc.)
    * Deposits created (via content providers and manually)
    * System events (e.g., title db exported, SWORD request made, PLN Monitor query executed, email sent, etc.)
* Log format: timestamp agent event outcome