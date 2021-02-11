Full Quip notes - https://quip.com/nJeeANatXEfz/NPSP-Engagement-Plan-Community-Sprint-Notes

Day 2

Folks to follow up with

* Amanda Styles - fundraiser for 15 years prior to current job -  ping her when we want her to jump in for us to gut check with her
* Lara Hoke Kimberley - can stop by to gut check
* Jillian Niler - 
    * We are (were, pre-pandemic) using engagement plans! This was to create a call schedule for registrants for our P2P event (a welcome call and then a regular "check-up" call) with different schedules for new vs returning registrants. I don't actually understand how to use Slack but happy to explain more 
* 
* Bill Florio - set up EP for agile project management BUT haven’t been able to use it yet
* Dodi Friedenberg
    *  I have a few wishes that have been expressed to me regarding the feature - super quick before the meeting ends: like what if you start multiple engagement plans that overlap - like for an opportunity and for a contact. Also, delete tasks if delete engagement plan. And especially - oh maybe this is more of a Level thing - but be able to have a complex set of criteria to determine Engagement plan kickoff.
* 

(Possible) Options

* Education
* Recipes
* Discontinue Engagement Plan 
* Update Engagement Plan: That is a year and a half out
* Automation with Flow Templates

    * 

working version - Vision Statement (supported by Needs Around Engagement Plans)

Design a new, Enterprise Nonprofit Cloud tool that works for the small organization with few resources, but robust enough for larger organizations with more complexity.  The tool should provide additional functionality beyond standard activity and tasks for all parts of the organization.  The tool needs to be able to be flexible and dynamically adapt to changes in process all while being user friendly and free.  

In our work, we completed a list of needs that can not be met by the current model.  This new tool should address all those identified needs listed below.



* vision a new solution rather than updating the current


Why

* make things easier for small orgs that don’t have access to a consultant or admin
* standardize touch points with constituents
* provide functionality around standard activities and tasks - take it beyond 
* support audit trails


Aspirations

* be able to adapt and be flexible in order to work with nonprofit complexity and nuances 
* be able to dynamically adapt to changes in process
* needs to be user friendly - simple enough for non-techs but robust enough for the advanced admin/needs
* be able to handle complexity, but also minimalize user error and poorly designed plans


Requirements

* be able to manage repetitive tasks across objects
* be able to trigger in tool based on record changes or creation and not rely on manual input
* grouping tasks in a plan for easily identifying process - for visibility and easier management
    * want to see all open tasks by specific task
* be able to handle dynamic task assigning
    * for defining user
    * for defining which task gets assigned
    * for defining timing and due dates
* be able to stop/cancel task mid flow
    * with a choice of mass deleting open tasks or marking as canceled/closed
* be able to reassign tasks mid flow
* be able to mass update open tasks if needing to update parent template/plan
* more robust reporting of visibility of record’s open plans
* need to be able to set tasks before milestone date (hard-coded or pulled from record)
* keep multiple plans from being applied 
    * popup notification
    * audit report of records with parallel plans applied
* be able to support multiple activity record types in task assignment


Inspiration

* approval process idea as a model (not actually use the tool) 
* way of linking with Einstein or Next Best Action 




How to Use Existing Engagement Plans Successfully

 (to live in-app, either as splash page, in-app guidance, or on-page lightning components)

* Keep it Simple and Plan Before You Build
    * Considerations before building and limitations
        * Uses activities (gets archived after a year and can’t be included in reports and exports -but can still be seen on records)
        * Be thoughtful with who is being assigned the tasks as well as the task timing.  Improperly planned and assigned tasks can result in users being inundated with tasks all due at the same time.
        * Deleting/removing a plan will not pause, stop, or cancel future tasks - those will need to be manually deleted
        * If an applied plan needs to have future tasks assigned to a new user, those tasks will need to be manually reassigned.
        * Engagement Plan Template tasks can’t be used to set of days before a date, only x number of days out
        * Engagement Plans work well with the use of Levels, but if another Level is achieved, the previous level tasks do not get removed or closed out resulting in two sets of duplicate or conflicting tasks from the multiple Level applied plans.
        * Engagement Plans are designed to be assigned manually, unless using in conjunction with Levels. For automatic assignment, you need to be familiar with an automation tool and access to the Setup Menu.
        * Try not to create tasks, especially Dependent Tasks,  with potential outcomes that can result in future tasks being unnecessary as these will need to be manually deleted or closed
            * Examples
                * Donor Flow including steps like
                    * Intro Call
                        * Invite to Event
                        * Add to VIP newsletter
                    * what happens if the intro call results in a “I’m not interested” or “Please don’t contact me again” conversation?
                * New Volunteer Flow
                    * review application
                        * waivers signed
                            * background checks
                                * schedule training
                    * what happens if the application is declined or they do not pass the background check?
            * Potential workaround
                * Instead of a single Engagement Plan with all the steps, consider breaking the Template up into multiple Plans -assigning the next one only if the previous Plan is completed and eligible to continue.  
* Examples of potential simple templates
    * Major Donor Prospect - assign at Account/Household level
        * review giving history to date
        * google search individual
        * email board to see if known 
            * intro phone call
    * New Volunteers- example of separating plans instead of trying to do it all in one
        * New Volunteer Part 1 - assign at Contact Level
            * email waivers
                * attach signed waivers to record
                    * complete background check 
        * New Volunteer Part 2 (applied if pass background check)
            * schedule volunteer training
                * confirm attended training
        * New Volunteer Part 3 (applied after attend training)
            * new volunteer 6 month review
    * Approved Grant - assign on Opportunity
        * attach signed agreement
            * enter grant information (enter start, end date, enter payment schedule, report dates)
            * create tasks for creating reports before due dates
* check out resources while planning
    * Moves Management with Nonprofit Success Pack Trailhead - Moves Management with Nonprofit Success Pack | Salesforce Trailhead (https://trailhead.salesforce.com/en/content/learn/modules/moves-management-with-nonprofit-success-pack)
    * NPSP Videography - NPSP How-To Series: Engagement Plans (https://www.youtube.com/watch?v=VzpuBJV9_es) & NPSP How-To Series: Levels with Engagement Plans (https://www.youtube.com/watch?v=rViKhzQHPBM&ab_channel=NPSPVideography)
    * NPSP Documentation on Engagement Plans - Power of Us Hub (https://powerofus.force.com/s/article/NPSP-Create-and-Manage-Engagement-Plans)
    * Blog post, “The beauty of using Salesforce’s Engagement Plans for donor engagement” - https://idealistconsulting.com/blog/beauty-using-salesforces-engagement-plans-donor-engagement



Vision Statement 

Design a new, Enterprise Nonprofit Cloud tool to replace Engagement Plans that works for the small organization with few resources, but robust enough for larger organizations with more complexity.  The tool should provide additional functionality beyond standard activity and tasks for all parts of the organization.  The tool needs to be able to be flexible and dynamically adapt to changes in process all while being user friendly and free.  

In our work, we completed a list of needs that can not be met by the current model.  This new tool should address all those identified needs listed below.

Needs

* be able to manage repetitive tasks across objects
* be able to trigger in tool based on record changes or creation and not rely on manual input
* grouping tasks in a plan for easily identifying process - for visibility and easier management
    * want to see all open tasks by specific task
* be able to handle dynamic task assigning
    * for defining user
    * for defining which task gets assigned
    * for defining timing and due dates
* be able to stop/cancel task mid flow
    * with a choice of mass deleting open tasks or marking as canceled/closed
* be able to reassign tasks mid flow
* be able to mass update open tasks if needing to update parent template/plan
* more robust reporting of visibility of record’s open plans
* need to be able to set tasks before milestone date (hard-coded or pulled from record)
* keep multiple plans from being applied 
    * popup notification
    * audit report of records with parallel plans applied
* be able to support multiple activity record types in task assignment

Next Steps

* submit Vision Statement and How-To to SFDO
* request SFDO address the How-To in-app need
* request SFDO consider new tool on roadmap to replace Engagement Plans
* low priority - Update documentation with all the considerations - https://powerofus.force.com/s/article/NPSP-Create-and-Manage-Engagement-Plans




Resources

* NPSP How-To Series: Engagement Plans (https://www.youtube.com/watch?v=VzpuBJV9_es)
* NPSP How-To Series: w/Levels https://www.youtube.com/watch?v=rViKhzQHPBM&ab_channel=NPSPVideography
* Trailhead Moves Management - Moves Management with Nonprofit Success Pack | Salesforce Trailhead (https://trailhead.salesforce.com/en/content/learn/modules/moves-management-with-nonprofit-success-pack)
    * Power of Us Hub (https://powerofus.force.com/s/article/NPSP-Create-and-Manage-Engagement-Plans)
* A Simple Month-by-Month Cultivation Plan for Major Gift Donors (https://www.amyeisenstein.com/simple-month-by-month-cultivation-plan-major-gift-donors/)
* Salesforce duplicated TaskRay as Action Plan - paid feature of Financial Services - Learn About Action Plans Unit | Salesforce Trailhead (https://trailhead.salesforce.com/en/content/learn/modules/action-plans-in-financial-services-cloud/learn-about-action-plans)
* The beauty of using Salesforce’s Engagement Plans for donor engagement (https://idealistconsulting.com/blog/beauty-using-salesforces-engagement-plans-donor-engagement)
* Algoworks Task Manager for Salesforce - Algoworks Solutions Inc - AppE... (https://appexchange.salesforce.com/appxListingDetail?listingId=a0N3A00000EONgMUAX)
* Tasks Component for Salesforce - Webider Corp - AppExchange (https://appexchange.salesforce.com/appxListingDetail?listingId=a0N3A00000EcrhGUAR)
* The beauty of using Salesforce’s Engagement Plans for donor engagement (https://idealistconsulting.com/blog/beauty-using-salesforces-engagement-plans-donor-engagement)

