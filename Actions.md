# Aaaaand ... action

Actions, the actual goal for this tool, and definitely worth its own section :laughing: 

As time goes by, more and more actions will be added to the _Actions_ menu:

![](images/Menu-Actions.png)

***

### Validate

Validation, the cause which triggered me to dig into Satisfactory save games and to write a tool for doing such automatically. Still only capable of doing simple validations on value ranges, but more to come in future to find even nastier bugs to smash :grinning: 

When triggered, a progress bar pops up to keep you entertained while waiting on the outcome
![](images/Action-Validation.png)

Shortly afterwards, or not as shorty afterwards with biiig saves reaching a 200MB or more, you'll be presented the results, either good

![](images/Action-Validation-Ok.png)

or ... oh my ... bad ... or good as those errors might be the cause for those crashes you're about to fix

![](images/Action-Validation-Errors.png)

You're advised to hit _Yes_ to see the actual troublemakers

![](images/Action-Validation-Report.png)

As you can see, scaling is way of ... even the smallest :atom: is several billion times bigger than those stingers :laughing:

You're also advised to _Save_ the report to assist you with finding those references later on as my tool still lacks saving, so you've to use other means with getting rid of those dmaged entries, for example, Goz3rr's savegame editor which can be found on [[Goz3rr's Github|https://github.com/Goz3rr/SatisfactorySaveEditor]].

### Compare

If triggered, this will query for a second savegame to compare against. After all node from both saves are compared, which will take quite a while on huge saves, you will be presented either

![](images/Action-Compare-NoDifferences.png)

or

![](images/Action-Compare-HasDifferences.png)

Hitting _Yes_ will open up the differences dialogs as shown below: 

![](images/Action-Compare-Results.png)

The top-left buttons allows you to fine-grain visualisation by showing/hiding rows:
* Left missing in right
* Differences between left and right
* Right missing in left
