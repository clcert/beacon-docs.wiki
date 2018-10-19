## Beacon Availability

*service*: AWS Lambda<br>
*name*: beaconAvailability<br>
*description*: tests the availability of four endpoints of the beacon service. Those endpoints are: `/`, `/viewer`, `/beacon/2.0/pulse/last` (not cached) and `/beacon/2.0/chain/4/pulse/1` (cached). The script runs *every hour*.

*service*: AWS SNS (Simple Notification Service)<br>
*name*: BeaconAvailability<br>
*description*: it is an email notification service to cgomez@clcert.cl

*service*: Amazon CloudWatch<br>
*name*: BeaconAvailabilityThreshold Alarm<br>
*description*: an alarm is raised if there are two or more errors (exceptions raised) in the beaconAvailability lambda service. Then when the alarm is raised a notification will be send to BeaconAvailability SNS service. 

## Beacon Chain Verifier

*service*: AWS Lambda<br>
*name*: beaconChainVerificator<br>
*description*: under construction

## Under Construction

- Real-time External Events Verifier
- Automatic Pulse Backup
- 