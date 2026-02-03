# 01-29 Meeting: GCP System Update - Process Registration, QD Association, and Recipe Configuration

# Meeting Notes
## Meeting Information
> Date: 2026-01-29 08:10:06
> Location: [Insert Location]
> Participants: [Insert Names]
---
## Meeting Notes
### Process Change and Registration System Update
- Discussion focused on putting registrations onto the platform and confirming implementation details
- Barry had conducted intensive registration discussions earlier in the morning
- The team discussed options for handling different selection scenarios (e.g., when users select B but only want to follow A's option, or only C's option without same options)
- Two main problems were identified:
  - When pushing ground baseline, occupation-related issues may occur
  - Need to secure certain routes for engineers who already have established routes
- Proposed solution involves IT helping users through specific methods (e.g., clothing/dress-related approaches)
- GCP should allow users to select projects they want to create without forcing re-simulation
### Combination Setup and Exception Handling
- System will set up all required combinations for users due to previous process errors
- Concern exists about making systematic changes to remove or modify settings
- Users requested adding a column to the intro next door table for tracking change processes
- When relationships change, the system will allow relationship modifications
- Even when relationships don't change but remain in process, users need options to modify them
- System will check conversion monitoring and allow process changes while opening up certain exceptions
### Attribute and Process Modification Workflow
- When conversion is D, system will check general CO relation and verify if it's in ABC
- User will be able to see information after checking, displaying all relevant details including process names
- Users want to add a second opt-in and change process names from TBD to other process names
- Two methods available: changing B directly or using alternative approaches
- First method: change relationships; second method: work with existing relationships from first round
### Form and Attribute Selection Interface
- User interface displays building case with compound survey or commercial banknotes options
- After importing two steps and attributes, users select desired functionality
- System populates Conflict Attribute Execute Rule Table for user selection
- Users must provide extension name, choose process type, and specify change type
- If creating new process, users select "create" change type and provide copy-from process name and new process name
- Baseline change options available, allowing users to redo work steps if needed
### Single Attribute Limitation and GCP Query
- Discussion confirmed that forms should only allow one attribute per conversion
- Applies to HBM TV and other systems requiring multiple scales
- System autopopulates with single value when only one attribute exists in form field
- When attribute is selected from drop-down, system queries GERV to see steps identified and existing setups
- All actions will be set in GERM module as exceptions
- When updating from TBD process to new process, system modifies GERM grid accordingly
### TBD Process Handling and Automation
- Team discussed creating new change type called "use dummy process"
- When users select this change type, system will automatically populate TBD
- This approach more convenient than requiring manual TBD entry
- Deviation groups and SWR exceptions should be excluded from attribute combination display
- System will extract registration table as isolated tab and generate related space
### Completion Workflow and System Fields
- Discussion about automation vs. manual selection for change completion
- Need clear logic to identify when changes are complete and ready for next route
- Proposed solution: provide system field that automatically changes to "yes" when user makes changes
- User manually changes field to "no" when change is complete
- Next route's impact condition will depend on this field setting
- Users can make changes freely, system presents options for modification
### Final Approach for Dummy Types
- Team decided to allow users to select dummy types
- System will force TBD process initially
- Users can later change type through interface to modify process
- System will still create full compilation list for all scenarios
### GEM Setup Design and Workflow Configuration
- GEM setup design currently focuses on combination setup, allowing conversion owners to decide if they need a custom design
- The setup is divided into two main parts: company decides to use the same design, or proceeds with new design selection
- Form structure discussed was previously presented at a NISO workshop two years ago
- Most information will be pulled from existing systems (PCRB or GCP) with automated data extraction where possible
- Attribute portion will serve notification purposes for combinations
- The attribute include/exclude table previously discussed will be moved out since applications are now being integrated together (germs, LMS, etc.) rather than being siloed
- The team agreed to review whether certain legacy fields can be removed or consolidated now that the systems are being integrated
### Process Search and Selection Functionality
- Search functionality will allow users to search for existing processes using process name or partial name matching
- The search should be efficient and user-friendly, similar to the existing term grade search function already in production
- Single selection approach will be used for process selection per step
- If multiple steps exist, each step will have its own single selection option
- For steps with multiple exception combinations, each combination can have one process assigned
- Multiple selection is not being considered to maintain simplicity
### Tools Association and Configuration
- When a new exception is created, there's a question whether to automatically attach all tools from the selected reference process
- If "yes" is selected, all tools (potentially 100+ tools from the original process) will be auto-attached
- If "no" is selected, a pop-up window will show all available tools for manual selection
- Concern raised about long dropdown fields when many tools are involved
- Current GCP behavior auto-populates tools when topic forms are added
- Suggestion made to eliminate the yes/no question and instead always bring all tools from the reference process, allowing users to modify via checklist if needed
- Smart UI will determine which data fields users can modify (data in green should not be touched by users based on preconditions)
- The team is leaning toward removing the explicit yes/no question and defaulting to copying all tools, with users able to modify via the checklist interface afterward
### Equipment Group Management and UI Issues
- Multiple selection and bulk deletion capability is needed for equipment groups
- Current issue: equipment groups appear in jumbled order when the form opens (should maintain default sorting)
- When multiple steps are selected, the same equipment group may be listed multiple times across different steps
- Concern about duplicates showing when doing bulk edits across multiple rows
- Team confirmed that the duplicate display issue has already been fixed in the system
- Users should be able to select multiple items (Ctrl+click) and delete in one action rather than clicking delete for each individual item
### Process List and Quality Documents (QD) Association
- Discussion on whether to copy process lists and QD associations from reference process to new process
- Default behavior proposed: all present lists will be copied to the new process, with users able to modify selections
- Important dependency identified: new processes need to be created before QD can be associated/protected
- Current business practice at some sites: QD is associated when recipe requests are created, which happens before conversion documentation
- Challenge: system needs to prevent proceeding without QD association, but process must exist first for QD to be linked
- Some sites use RPA (Robotic Process Automation) to identify processes without accepted QD and trigger creation
- Concern raised about aligning automation approach with new system capabilities
- QD creation and association is a dependency that emerged after the original requirements workshop
- Decision needed on how much of this workflow should be included in the current scope
### Quality Definition (QD) Setup Process for Fab Conversions
- Main focus is on creating Quality Definitions (QDs) - this is identified as the number one priority task performed daily
- Current process varies significantly across different fab facilities (Fab 4, Fab 6, Fab 10, Fab 15)
- QDs are created outside of the conversion GCP (General Change Process) and exist before the conversion takes place
- During conversion GCP, only traffic is changed (approximately 10% of traffic) when implementing QDs
- QDs are associated with production processes that must be created in advance
- Fab 4 and Fab 6 follow a similar approach: test wafer travelers and QDs are NOT included in Class 1-3 GCPs; they are kept separate
- At conversion GCP, teams only attach pre-existing processes to specifications
- Fab 10 follows the same methodology as Fab 4 and Fab 6
- Fab 15 appears to have a different approach, more aligned with OMT (Operations Management Team)
- When creating new programs or changes, new QDs must be created first
- Production processes are created before conversion, tested with travelers, then attached during conversion
**Process Flow:**
- QD creation happens outside GCP framework
- Test wafer type, traveler, and QD are all set up with one GCP before conversion
- Production process is created within advance GCP
- During conversion, the pre-configured production process is simply attached to the specification
- QD controls the process - once GCP is approved, everything should be fully configured
### Technical Constraints and System Limitations
- Recipe configuration varies by process type: film processes, box tools, PVD films use production recipes; CMP, Photos, Wet processes use different approaches
- Some areas don't use production processes at all, relying on existing recipes
- Current Class 1-3 regulations allow QD modifications for existing definitions when copying (e.g., Diffusion)
- Minor adjustments like Load Map changes are permitted under current regulations
- Only QD modifications and creation of new QDs are allowed during conversion GCP
- Anything requiring new travelers or changes outside QD system must be completed before conversion
- QDs must be attached to production processes to enable tool operation
- If QD is not properly set up on tools, inhibits will trigger and prevent operation
- QD runs on cycles (e.g., every 24 hours), stopping production until ball runs again
- Failed QD runs lock down tools entirely
- Without QD attached to production process, wafers will continue running without proper controls
- If production process changes before QD is set up on tools, there's no protection for the tool
- QD health checks are critical for tool protection
- Switching to auto-write when write fails could threaten product if QD isn't properly configured
### Association of QDs to Processes and Tools
- Two main types of associations needed: Process QD Assignment and Tool QD Assignment
- QDs are attached to processes in curriculum books
- Processes are then attached to specifications
- Processes are configured to run on specific equipment groups
- Equipment groups also need QD attachments
- The conversion GCP doesn't create new QDs or update existing ones - only makes associations
- Core operations include "Associate Process QD" and "Associate Tool QD"
- Both process QD and tool QD assignments may be needed simultaneously
- Forms need to capture whether it's a process QD or tool QD being assigned
- Multiple fields need to be provided during association process
- Call steps may need updating if necessary
- Current GCP workflows don't allow updates to call steps with undefined settings
- This would require reforms to allow undefined steps to be updated
- Association forms are too complicated for existing workflows
- Need to simplify input requirements
### Cross-Site Alignment and Tooling
- Different sites use different tools and processes for QD management
- Some sites use Smart QD, RPA (Robotic Process Automation), and QD web tools
- QD web is used for cross-reference purposes at some sites, but not for new QD setup
- Central tools are used for cross-reference phase
- RPA is used for creation and cross-reference phases at some locations
- Sites have unique QD web implementations
- Concern raised about IT resources for QD enhancements when there are no current priorities
- This functionality is not currently online/available in the system
- The planned approach is: one GCP for setting up QD, Definitions, and Cross Reference
- Adding QD functionality could lower priority of other initiatives
- Timeframe concerns - don't want to delay 14 months
- Need to understand full scope of what's being requested from IT perspective
- All MES (Manufacturing Execution System) changes represent significant requests
- Development team may not fully understand the magnitude of effort required
- Two main aspects: QD creation and QD association
- QD creation can potentially be handled by existing RQD tools
- QD association is the critical IT development need
### PCRB Review Process
- PCRB (Process Change Review Board) meetings should verify QD data before GCP submission
- QD selection and data verification should happen during PCRB review
- PCRB acts as checkpoint to ensure QD is set up before conversion GCP proceeds
- QD setup should be completed well in advance of conversion
- If QD doesn't exist when conversion owner fills out GCP and selects "new process," they cannot submit the GCP
- A separate GCP must be submitted first to set up the QD
- PCRB validates that QD has been properly configured
- This prevents conversion GCPs from being submitted without prerequisite QD setup
- Ensures proper sequencing of activities
### Process Exception Configuration and Quality Step Integration
- Process exception allows sharing within the internal traveler to minimize system impact
- The selected process in the exception will change and run the corresponding quality (qual) step
- When a process is selected in the exception, it will run whatever defaulting logic is configured
- Trigger mode immediately executes the qual when attached to tool view, while non-trigger mode waits until the qual is due
- Qual frequency and timing are defined within the qual definition itself
- Team acknowledged this topic requires more detailed discussion post-workshop through automation and forms
### QD Assignment and Migration Logic
- System Q157 already has logic to attach existing QDs through "copy from process" functionality
- Adding new QD assignments on existing QDs requires additional logic implementation
- QD associations need to follow specific regulations per PG 168-1-QD
- Team previously discussed and signed QD agreements online
- When performing transformations, teams typically request removal of excessive QDs to improve two-view loading performance
- QD associations can be removed without archiving the actual QD records
### QD Cleanup and Process Archiving
- Process archiver handles cleanup of unused processes
- QD unassignment is separate from process archiving
- Process archiver does not archive processes if QD associations still exist
- CASL GCP processes generally do not unassign QDs from processes that are no longer valid
- Golden process QDs will remain even after transitions; cross-references with new processes depend on correct setup
- Cleanup requires removal from old PORs not in use
### New Setup Process and Recipe Configuration
- New setup actions align with previously discussed workflow
- Setup requires new recipe configuration with reference recipe and new recipe setup names
- Character count restrictions need to be implemented in the view to prevent excessive input
- Recipe naming conventions apply to all areas, not just CDP
### Recipe Documentation and Build Rule Requirements
- Smart form does not force updates to worldwide recipe documentation or films
- PCRB action items would be needed for documentation updates
- Different areas use different approaches: some use build rule, others use recipe file path
- F10 uses different handling methods for build rules
- API does not currently check build rule configurations
- Manual checks for recipe setup need to be built into automated validation
### RFM (Recipe File Management) Configuration
- RFM enablement needs validation against tool capability
- If RFM is not populated in the database, waiver functionality will not work
- PCRB should validate RFM requirements before GCP can proceed
- If downloader's recipe body is set to true, RFM setup is required
- RFM must be configured before system setup to avoid wafers being stuck
- Tool installation typically sets recipe body download to true if the tool is RFM-capable
- Fab6 handles RFM separately through buddy checks (upload recipe and launch recipe)
- Recipe body download and recipe program update are not configured during system setup for certain operations
### Platform and Computer Updates
- GCP functionality requires platform updates
- Computer systems need to be updated whenever new features are provided
- Updates must occur before PCRB approval to ensure proper configuration
### RPA Setup and Recipe Template Configuration
- Discussed how RPA elements should be selected and modified within templates
- Current procedure requires deciding which RPA elements need to be retrieved from RPA settings
- Questions raised about why recipe content errors occur in new procedure settings
- Each PAP (process) will have its own evidence when GCP (process) is implemented
- GCP homepage pages will update individually based on each page's settings
- RPA Setup List section is used to copy reference data and allow users to configure or auto-set parameters
- UI form will accommodate all discussed exception combinations for the Jump section
### Process Selection and Bulk Editing Procedures
- Discussed assisting process selection using table format with amendments
- For scenarios with multiple RPA elements (e.g., 40 RPAs), users would create a CAD process and replace parameters multiple times
- Process steps would involve selecting elements and adding multiple RPA elements
- Bot Edit function would require pasting 40 times and clicking OK
- Using N AND is risky because each field has a GEN TEMPLATE and PARAMETER ID in the background
- Different PARAMETER IDs may share the same color
- Renaming by color may not be necessary; instead, look up RPA module for recipe name parameter and perform replacement
### Search and Replace Functionality for Recipe Names
- Discussed grouping capabilities for RPA elements
- Search sales functionality exists but is not officially supported
- 90% of changes require re-import
- Collapse functionality applies not only to RPA but also to recipe name, recipe body, RPA recipe name, and rules
- Everything with "recipe" is filled partially
- Preview available after changes are made
### Bulk Replacement and Grouping Proposal
- Current bulk edit allows cell replacement by selecting columns and values
- Proposed enhancement: add grouping capability to find all recipe-related columns within RPA group
- This would make the process cheaper and more efficient when combining multiple similar recipe elements
- Subprocess and RPA are defined groupings that can be combined as pre-defined combinations
- Template can accommodate more RPA elements than currently exist (e.g., expanding from 62 to 150+ elements)
### Database Structure and Recipe Name Replacement Challenges
- Column naming is inconsistent across modules (e.g., "sp_underscore_name" vs. "name")
- Host configuration drives many template behaviors
- IT team needs to identify data structure patterns to understand grouping terminology
- Risk: modifying database structure could wipe out every process that touches affected fields
- Requires new recipe template and migration of all sets, which needs IT support and 5 delta
---
## Next Arrangements
- [ ] Add column to intro next door table for change process tracking
- [ ] Create new "use dummy process" change type option
- [ ] Implement system field for tracking change completion status
- [ ] Set up GERM module with pre-cloud base for data regeneration
- [ ] Configure form to allow only one attribute per conversion
- [ ] Implement automated TBD population when dummy process type is selected
- [ ] Review and remove legacy fields that are no longer applicable due to system integration
- [ ] Finalize decision on default behavior for tools association (auto-copy all tools vs. requiring selection)
- [ ] Implement multi-select and bulk delete functionality for equipment groups
- [ ] Verify that default sorting for equipment groups is working correctly in stage environment
- [ ] Define business process for QD association if it will not be built into the conversion workflow
- [ ] Align on approach for RPA elimination and replacement with system automation for QD creation
- [ ] Determine scope for QD creation and association features given post-workshop dependency
- [ ] Damien to help align QD setup processes across Fab 4, Fab 6, Fab 10, and Fab 15
- [ ] IT team to review QD association functionality requirements (both Process QD and Tool QD)
- [ ] Review and document the specific fields needed for QD association forms
- [ ] Address call step update limitations for undefined settings
- [ ] Follow up on tool QD assignments during upcoming tool meetings
- [ ] Clarify IT resource allocation and priority for QD enhancements
- [ ] Document differences between fab sites for operations alignment
- [ ] Discuss process exception details post-workshop through automation
- [ ] Provide snapshot/documentation for color naming conventions (database versus system display differences)
- [ ] Obtain assistance from CPE and CPIE teams for full-scale support
- [ ] Create lookup table for RFM-capable tools with default settings
- [ ] Implement character count restrictions in recipe setup view
- [ ] Build automated validation checks for recipe configuration and build rules
- [ ] Define action items for downloader's recipe RFM requirements
- [ ] Establish validation logic: if downloader's recipe body = true, then RFM must be configured
- [ ] Define standard grouping logic for RPA sections with specific column and value mappings
- [ ] Document which columns contain recipe names across different modules
- [ ] Evaluate IT resources needed to implement data structure changes for recipe name replacement
- [ ] Create logic anchor for safer database modifications
- [ ] Plan migration strategy for new recipe template implementation
---
## AI Suggestions
> **AI Suggestions**
> AI has identified the following issues that were not concluded in the meeting or lack clear action items; please pay attention:
> 
> 1. The exact logic for determining when changes are complete and ready to route to the next workflow step remains unclear and needs more precise definition to enable proper automation
> 2. The impact of allowing users to freely change processes without restriction may create data integrity or tracking issues that were not fully addressed in the discussion
> 3. The handling of deviation groups and SWR exceptions in the attribute combination display needs clearer specification for what should be included versus excluded
> 4. The timing for when the system automatically updates fields versus when manual user intervention is required needs more detailed workflow documentation
> 5. The relationship between baseline changes, TBD processes, and final process modifications across multiple routing rounds requires clearer process mapping to prevent confusion
> 6. **Quality Document (QD) Association Workflow** - There is a circular dependency where new processes need to be created before QD can be associated, but business practice requires QD association early in the workflow (during recipe requests). No clear solution was reached on whether this should be built into the system or handled through external business processes.
> 7. **Tools Auto-attachment Question Design** - The team discussed removing the yes/no question for tools attachment and defaulting to copying all tools, but no final decision was documented. This impacts UI design and user workflow significantly.
> 8. **RPA Elimination Strategy** - Sites currently use RPA solutions to identify processes without QD and trigger creation. The team acknowledged the need to eliminate these custom RPA solutions but did not define how system automation should replace this functionality.
> 9. **New Tool Creation Workflow** - The discussion confirmed that users will need to create new tools for new processes, but this was deferred as a separate change request. The scope and timeline for supporting this critical functionality remain undefined.
> 10. **Scope Boundaries for QD Functionality** - QD creation and association was added as a requirement post-workshop and represents a significant dependency. The team needs to clearly define what will be included in current scope versus what requires future enhancement.
> 11. **Cross-site operational alignment is incomplete**: Fab 15 follows a different QD setup process than Fab 4, Fab 6, and Fab 10. No clear decision was made on which approach should be standardized, and no owner was assigned to drive this alignment effort beyond a general mention of Damien helping.
> 12. **IT development scope and timeline uncertainty**: Concerns were raised about IT resources and the potential 14-month delay, but no concrete commitment was made regarding when QD association functionality would be developed or what the actual timeline and resource allocation would be.
> 13. **Tool QD assignment implementation details unresolved**: While tool QD assignments were acknowledged as necessary, the discussion deferred details to future "tool meetings" without specifying when these meetings would occur or who would lead them.
> 14. **Call step update limitation requires system reform**: The inability to update call steps with undefined settings was identified as a problem requiring system reforms, but no action plan or owner was assigned to address this technical constraint.
> 15. **Form complexity and field requirements not finalized**: Multiple participants mentioned that association forms are "too complicated" and need simplification, with references to "5-6 fields" that need to be configured, but the specific field requirements were not documented or agreed upon during the meeting.
> 16. **Recipe documentation update workflow is unclear**: The smart form does not enforce worldwide recipe documentation updates, but there is no defined process for ensuring PCRB captures these requirements. This could lead to misalignment between system configuration and documentation.
> 17. **RFM validation logic needs specification**: While the team agreed that RFM must be configured when downloader's recipe body is true, there is no clear decision on where this validation occurs (PCRB stage, GCP stage, or system setup), which could cause wafers to be stuck if not properly validated.
> 18. **Build rule versus recipe file path handling lacks standardization**: Different areas use different approaches (build rule vs. recipe file path), but no standardized validation or configuration approach was established to ensure consistency across all areas.
> 19. **QD unassignment process lacks clear triggers**: While the team discussed that QDs can be unassigned without archiving, there is no defined process or criteria for when QD unassignment should occur, particularly during process changes or GCP execution.
> 20. **Cross-area recipe naming validation requirements undefined**: Although recipe naming applies to all areas, the specific validation rules and enforcement mechanisms for different area requirements (CDP, all areas) were not clearly defined or assigned for implementation.
> 21. No clear resolution on how to safely implement database-level recipe name replacements across RPA elements without risking data loss in existing processes
> 22. Inconsistent column naming conventions across different modules (subprocess vs. RPA) need standardization before bulk replacement features can be reliably implemented
> 23. The grouping mechanism for RPA elements lacks a defined pattern in the data structure, requiring veteran IT resources to analyze and implement
> 24. Migration path from current recipe template to new template structure requires 5 delta and IT support, but no specific timeline or resource allocation was established
> 25. Risk assessment incomplete for the proposed bulk replacement functionality - no rollback strategy discussed if modifications affect unintended processes