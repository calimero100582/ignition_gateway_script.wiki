# Documentation
Description of scripts available within this project

## Alarm
Scripts related to alarms in Ignition

### queryStatus
A redirection of system.alarm.queryStatus, allowing a call using ```runScript``` in an expression tag
```python
def mt.alarm.queryStatus(minPriority = 0, maxPriority = 4, tagPath = None, displayPath = None, includeAcked = True, includeCleared = False, includeShelved = False)
    """
    Queries the current state of alarms. The result is a list of alarm events, which can be parsed for
    individual properties. The results provided by this function represent the current state of alarms
    """
```