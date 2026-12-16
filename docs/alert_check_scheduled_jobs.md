# Alert Check Scheduled Jobs

Two sets of alerts (Medical Safety Alerts and Travel Advice Alerts) are critical, so it's important to check that they have gone out correctly. To do this we have [a pair of scheduled sidekiq jobs](https://github.com/alphagov/email-alert-api/blob/main/config/sidekiq.yml#L50-L57). These jobs use the public search API to find a list of relevant Content IDs, then iterate that list checking for the existence of at least one Email record which has that Content ID and a notify_status of "delivered", and which was created after the public update time . Via the prometheus collector, we return metrics of the number of alerts and the number of alerts that have at least one delivery record. Ideally those number should be the same (0 & 0 is okay, 2 & 2 is okay, but 2 & 1 is an alert state).

The jobs run every 15 minutes, and checks for alerts that meet the following criteria from the Search API results:
- document type is `medical_safety_alert` or `travel_advice`
- is in the 50 most recently updated documents of that type
- created at least one hour ago (very new alerts are excluded)
- created no more than 2 days ago (older alerts are excluded)

## Fallback to active polling

As a backup in case there are no emails with a notify_status of "delivered" (this can happen if the callback url from notify gets mass-blocked), the system will explicitly poll Notify for the status of emails related to the alert. It will poll up to a hundred different emails, and only if none of them have been delivered will the alert state be set.

## Multiple changes to a content item

It is possible that a given travel advice item or medical alert might be updated more than once in two days, but there's no way to know about that through the Search API (we can only find out the last update to a given page). In this case we can only check that emails were delivered after the last public update. The 1 hour lag before an alert becomes checkable plus the 15 minute update frequency means that if a change happens between 60 and 75 minutes after the previous change the system can only confirms that emails were sent out for the most recent update, and if further proof of the previous update is needed a developer will have to check that manually. If the change happens later than 75 minutes, both changes will have been checked by separate runs of the job.

## Dependencies

This system depends on the Search API structure, so radical changes to the search API's results format may cause problems.

## Manual Checking

There is a rake task to create a subscriber to both the medical and travel alerts. In production this account will persist, but if you want to use it in integration you will need to run the task before testing, because integration can only send to one email, and the email anonymisation process during database syncing will remove that one email address.

```
kubectl config use-context govuk-<ENVIRONMENT>
govuk-cli jobrequest create email-alert-api --follow -- bundle exec rake alert_listeners:verify_or_create
```

The listener subscribers receive emails into Microsoft Outlook shared mailboxes:
- Production: [Email Alert API Alert Listener](https://outlook.cloud.microsoft/mail/email-alert-api-alert-listener@dsit.gov.uk/)
- Staging: [Email Alert API Support](https://outlook.cloud.microsoft/mail/email-alert-api-support@dsit.gov.uk/)
- Integration: [Email Alert API Support](https://outlook.cloud.microsoft/mail/email-alert-api-support@dsit.gov.uk/)

See also [Receive emails from Email Alert API in Integration and Staging](receiving-emails-from-email-alert-api-in-integration-and-staging.md)

## Testing

To test the alert in integration:

1. Run [the task above](#manual-checking) (to create the listener)
2. Create a [medical alert](https://specialist-publisher.integration.publishing.service.gov.uk/medical-safety-alerts) or [travel advice](https://travel-advice-publisher.integration.publishing.service.gov.uk/admin) update
3. Wait one hour - you should see no alert initially (because hopefully the [Integration listener account](https://outlook.cloud.microsoft/mail/email-alert-api-support@dsit.gov.uk/) will have received the email)
4. To trigger the alert, first find out the `content_id` of the alert you have just published, then open the console and update the emails for that.

```
kubectl config use-context govuk-integration
kubectl -n apps deploy/email-alert-api -- rails c

(Rails console)
> Email.where(content_id: <your content id>).delete_all
> PollingAlertCheckJob.new.perform(<your document type, either "medical_safety_alert" or "travel_advice">)
```

The [alert check worker](https://github.com/alphagov/email-alert-api/blob/main/app/jobs/polling_alert_check_job.rb) will find no emails with notify status "delivered", and nothing to actively poll (no emails with notify status `nil`), and will set the alert metric. Prometheus should collect the metrics after a minute, and set off the alert.

## Support Tasks

To check the emails sent out for a specific Content ID (if an alert goes off), you can use this task:

```
kubectl config use-context govuk-<ENVIRONMENT>
govuk-cli jobrequest create email-alert-api --follow -- bundle exec rake  support:emails:stats_for_content_id[<CONTENT ID>,<START_DATE (optional)>,<END_DATE (optional)>]
```
