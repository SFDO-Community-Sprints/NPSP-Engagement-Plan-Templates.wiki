Original notes here - https://quip.com/nJeeANatXEfz/NPSP-Engagement-Plan-Community-Sprint-Notes

NPSP Engagement Plan - Community Sprint Notes

# Group Members
* TJ Warfield - Group Leader -  tj@DataGeeksLab.com
* Jaswinder Rattanpal - jrattanpal@salesforce.com
* Melissa Hill Dees melissa@handsonconnect.org
* Fiona Rosenthal - fiona.rosenthal@northpeak.com 
* Deb Van Zegeren - debra@clfoundation.org
* Sheila Powell - sc.powell@outlook.com
* Deborah Dimasi - ddimasi@gmail.com

# Day 1

## _Features_

* NPSP Videography on Engagement Plans - https://www.youtube.com/watch?v=VzpuBJV9_es&ab_channel=NPSPVideography
* allow you to capture repeatable tasks and then automate the task sequences—improving collaboration and productivity.
* due diligence for grants
* automatically assign task owners and deadlines for specific engagements

## _Engagement Plans Uses We Have Seen_

* donor levels / major donors
* new donor flows
* standard case management - case managers list of touchpoints for each new case
* onboarding volunteers (background checks, etc)
* identify volunteers that would make good volunteer leaders
* board development
* create reminders for needed documents needing uploading
* event management
* grantmaking management - due diligence tasks
    * based on review phases

## _Engagement Plans Challenges_

### What Worked

* very simple task assignments - with only a couple of steps

### Challenges with applied templates

* if wanting to use them, because there are no preconfigured templates, it is daunting to try to figure out what to build
    * especially with flat donor base when they all have similar levels
* can’t go backwards *- 10 days BEFORE*
    * can’t set up tasks to do before an event or a date (gala events for instance)
    * can’t set tasks to get everything in place before a big campaign, gala event, etc.  
    * direct mail campaign calendaring - getting everything ready for getting the appeal out
* can’t cancel it mid plan
    * needed for multiple reasons
* multiple plans can get assigned in tandem
* poor data quality to start with
* not easily updatable by a Sys  Admin, should be used by internal
* once template used to create tasks, tasks no longer grouped by template, no way to tell which template belongs to an EP, and which EP
    * would love to have a lightning component that shows each template tasks together with checkboxes
    * get lost in activity feed and hard to find if activities are being properly logged
* If a staff member leaves, all tasks should be re-assigned, no easy way to do
    * need to be able to easily reassign all open tasks to new person
* No way to automate them through EP tool itself (can be automatically assigned with Levels - but Levels have their own limitations)
* 
* 

### Challenges with creating templates

* requires a lot of front-end decision making (to define donor groups/segments)
* got too complicated to use
    * too easy to design poorly designed plans
        * conflicting tasks
        * too many related tasks
        * can end up with too many touches in a short period of time (and may be with multiple people on touches)
* challenging to built internally with limited staff - need to bring in paid consultants to build out a lot of the time
* task overload for assignees - lack of nuance around assigning tasks to owners (can’t base this on business logic)
* no dynamic assignment options
* no conditional control/branching/dynamic filtering within task levels or to drive timing/due dates
* wish engagement plans have their own layout - only one layout for all tasks in plan
    * being able to use different record types for activities
* definition of segments (even something as ‘simple’ as Major Donors’ are so varying)
    * lots of complexity and nuances

### Challenges with automating

* if automation not carefully built, will create extraneous tasks
    * can end up retroactively applying to records if record is updated and automation triggered and plan applied
        * needs to mass delete tasks and clean up

### Ways built manually to get around the tool but still have moves management 

* don’t build at all because Engagement Plans not enough but don’t have skill/budget to manually create
* Process Builder and Flow
    * essentially build task creations in PB/Flow instead of EP
    * build add-ons to extend EP
    * cancel future tasks based on record activity


## _Needs Around Engagement Plans_

* *what is the most pressing improvement that can be made to EP?*
    * splash page of New to Engagement Plans?  with links to resources and guidance
        * in app guidance?  display splash page unless checks to not show again
        * component on lightning page layout that helps walk them through it?
    * PLANNING DOCUMENT
        * document that helps folks think through a template flow
        * to be used BEFORE building
    * use Flow Templates to automate the templates being assigned to record
* *Requirements for a rebuild?*
    * Group all the engagement plan tasks together and display as checkboxes in a lightning component
* needs to be robust and user friendly
* needs to be able to be used without having to build automation
    * otherwise have to use Flow
* don’t have to use every part of tool to be able to use it successfully
* recipes for ideas of templates of possibilities of use
    * especially around other objects
* prebuilt templates a challenge as there are so many ways to go about the same scenario
    * recipes are better 
        * can’t package recipes for install because templates are records and not metadata
        * can create script to create each recipe though
    * BUT - small nonprofits, brand new to NPSP - having a couple of prebuilt out of the box would be helpful
        * audience for templates
            * 
        * **are examples to get people to see what is possible and not trying to provide a template to be used out of the box
        * do we also need to add Process Builders to provide automation to trigger the automation?
        * EXAMPLE TEMPLATES
            * Major Donor Prospect - assign at Account/Household level
                * review giving history to date
                * google search individual
                * email board to see if known 
                    * intro phone call
                        * invite to a event
            * New Volunteer - assign at Contact Level
                * email waivers
                    * attach signed waivers to record
                        * complete background check 
                            * schedule volunteer training
                                * confirm attended training
            * Approved Grant - assign on Opportunity
                * attach signed agreement
                    * enter grant information (enter start, end date, enter payment schedule, report dates)
                    * create tasks for creating reports before due dates
            * 
* engagement plan directed at organizations (trusts, charities, grant-givers)
    * use for orgs and not just individuals
* 




## * *for report back day 1* 
    * ask for pro fundraisers that are willing to stop in tomorrow for a short period to give some feedback
    * slack us if you have any love/hate around engagement plans and why
    * using EP well?  chat us what you are using it for




