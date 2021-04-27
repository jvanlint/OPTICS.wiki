Welcome to the OPTICS wiki!


Here I am documenting various SQL queries and how to achieve the same results using Django query sets.

## Obtaining a list of destroyed enemy A/G units for a mission

### SQL
CREATE VIEW 'All Enemy AG Units Destroyed' as Select Event.mission_id as 'Mission ID', Event.id as 'Event ID', Event.action as 'Event Action', PrimaryObject.type as 'Primary Object Type', PrimaryObject.name as 'Primary Object Name', PrimaryObject.pilot as 'Primary Object Pilot', PrimaryObject.country as 'Primary Object Country', PrimaryObject.obj_group as 'Primary Object Group', PrimaryObject.tacview_id as 'Primary Object Tacview ID'
FROM Event 
INNER JOIN PrimaryObject
   ON Event.id = PrimaryObject.event_id 

WHERE Event.action = "HasBeenDestroyed" AND (PrimaryObject.country = 'ru' or PrimaryObject.country = 'xa') AND type !='Missile' AND type !='Parachutist' AND type !='Aircraft';

### Django

Step 1. Get a list of PrimaryObjects filtered by the CampaignID

`po = PrimaryObject.objects.filter(event__mission__campaign_id=1)`

This could also work for a mission id. Which production version would probably dictate.

Step 2. Limit this list to events that have the `HasBeenDestroyed` value in the action field.

`po2 = po.filter(event__action='HasBeenDestroyed')`

Step 3. Limit the countries to only `ru` and `xa` (or any defined countries that are enemy.

`filterlist = ['ru','xa'] `

`po3 = po2.filter(country__in=filterlist)`

Step 4. Limit the list to just types other than `Missile`, `Parachutist` and `Aircraft`

`filterlist=['Missile', 'Parachutist', 'Aircraft']`

`po4 = po3.exclude(obj_type__in=filterlist)`

## All Enemy Direct Hits

`so = SecondaryObject.objects.filter(event__mission__campaign_id=1)`

`so2 = so.filter(event__action='HasBeenHitBy')`

`so3 = so2.filter(event__primaryobject__country__in=filterlist)`


Final step...need to retrieve the record from PrimaryObject with same id as event


`for record in s03:`

`...     print(record.name)`

`...     print(record.event.action)`

`...     po = PrimaryObject.objects.get(event = record.event.id)`

`...     print(po.name)`



## Doing Group By type counting
https://stackoverflow.com/questions/629551/how-to-query-as-group-by-in-django
https://docs.djangoproject.com/en/3.2/topics/db/aggregation/#topics-db-aggregation
