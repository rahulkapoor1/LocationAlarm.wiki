# Welcome to the LocationAlarm wiki!

**Flow Charts** - Summarised flow chart to give overview.

## Login Flow - 

<a href="https://imgbb.com/"><img src="https://image.ibb.co/kv6PB9/login_flow.png" alt="login_flow" border="0"></a><br /><br />

## Alarm Create Flow - 

<a href="https://imgbb.com/"><img src="https://image.ibb.co/edKajU/alarm_create.png" alt="alarm_create" border="0"></a><br /><br />

## Alarm Delete Flow -

<a href="https://imgbb.com/"><img src="https://image.ibb.co/mx8CW9/alarm_delete.png" alt="alarm_delete" border="0"></a><br /><br />

## Location Track/Sync Service -

Two separate processes will execute in background. One is responsible to save location and other is responsible to sync locations with server. Database is synchronized between these.

<a href="https://ibb.co/eSDt4U"><img src="https://preview.ibb.co/hm6D4U/location.png" alt="location" border="0"></a><br /><br />

## Alarm Manager - 

Idea is to make repeat alarms and also need to alter <b>wake up<b> time in a case of Doze Mode, as in Doze Mode each application get Alarm trigger after atleast 9 minutes. So, we have to use - setExactAndAllowWhileIdle for Marshmallow and above to handle background services properly.

<a href="https://imgbb.com/"><img src="https://image.ibb.co/b3mD4U/doze.png" alt="doze" border="0"></a><br /><a target='_blank' href='https://aluminumsulfate.net/aluminum-oxide'>aluminum chemical symbol</a><br />
