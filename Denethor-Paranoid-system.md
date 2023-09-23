
**ATTENTION THIS IS NOT IN THE MOD YET. WILL BE ADDED IN THE NEXT UPDATE**<br/>
When starting as Gondor you will have to deal with Denethor getting more and more paranoid about the situation going on with Mordor.
The idea will be completely removed by crowing Aragorn as king. In total there are 5 stages. Going from `GON_denethor_0` to `GON_denethor_4`.

The following things will trigger an increase of paranoid:
* Mordor completing the Gather the Nazguls focus (by focus MOR)
* Harad joining the Dark Pact 
* Isengard rebranding (by focus ISE)
* Black Gate outskirts being annexed by Mordor (by focus MOR)
* Declaring Aragorn as rightful heir (by focus GON)
* Isengard joining the Dark Pact
* Dol Amroth leaving Gondor as puppet
* Rohan getting rid of Theoden

The following can be done to decrease paranoid:
* By completing the focus "Limit Denethor militair power"
* By completing the focus "Limit Denethor political power"
* By completing the focus "Prepare for the growing threat north"
* By completing the focus "Purge the crown loyalists"
* By completing the focus "Enforce the military loyalty"

### Events
All the events that increase the paranoid are defined within `Denethor_paranoid_chain.txt`

### Scripted effects
In `gondor_scripted_effects.txt` you can find all the paranoid-related scripted effects.
* `denethor_gets_more_paranoid` This will increase the paranoide. NOTE this only ups it if the country has GON_denethor_0 or higher
* `denethor_gets_less_paranoid` This will lower the paranoide. NOTE it doesn't remove it
* `remove_denethor_paranoid` This will remove the denethor paranoid idea no matter what stage it is

### Scripted triggers
In `gondor_scripted_triggers.txt` you can find all the paranoid-related scripted effects.
* `is_denethor_paranoid` Will check if Gondor still has any of the paranoid ideas.
* `could_denethor_paranoid_be_decreased` Will check if it can be decreased. Effectively checking if Gondor has GON_denethor_1 to GON_denethor_4