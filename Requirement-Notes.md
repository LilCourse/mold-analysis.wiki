
[One Good Requirement.md](https://github.com/LilCourse/mold-analysis/files/10779729/One.Good.Requirement.md)
# Requirements Notes

# General Requirement Statement Notes

## Product and Process Requirements
 The difference between the two requirements is that a product requirement is a need or constraint on the software to be developed. While a process requirement is a constraint on the development of the software.
###Functional and Non-Functional Requirements
The difference between the requirements is that a functional requirement describes the functions that a software or system executes, and focuses on capabilities or through testing "what does it do?". while a Non-Functional( also known as Quality) are the ones to act as constraints to the solution, they are also considered as (quality or performance).
##Requirements Construct
A requirement is a statement that expresses the client's needs, conditions, and applied constraints.
	A well-informed requirement requires one or more of the following:
		-the product shall meet current standards or the product w/ in the system should solve a problem, achieve an objective or address the client's concern.
* It's qualified by measurable conditions
* it's bounded by constraints, (achievable tasks)
* The product should perform the given tasks provided by the stakeholder or functionality of the system, (not in terms of the capability of the user, client, or operators)
* it can be verfied(how the product function within the system )

In writing a requirement it needs:
	> * - Condition
> * 	- Subject ->(System software etc) 
> * 	- Action ->( What shall be done)
> * 	- Object-> (How does the action impact the object)
> * 	- Constraint with the system
	
Constraints can generalize to these factors in requirements (Examples):
	> * -The interface existed (i.e tools, or content) that can't be changed. 
> * 	- Physical Size limit
> * 	-laws of a particular country
> * 	-pre-existing technology platforms
> * 	-maintenence constraints 
> * 	-user/operators capabilities and limitation
	

##Characteristics of individual requirements
* Necessary: Defines an essential characteristic, capability, or quality factor.

* Appropriate: The specific intent and amount of detail of the requirement are appropriate to the "level of an entity" (referring to the scope). 

* Unambiguous: The requirement is stated s.t it can be interpreted in one way and it's easy to understand.

* Complete: the requirement of the necessary capability, characteristics, quality, and constraints to meet the client's needs without needing additional information to understand the requirements.

* Singular: The requirement states a single capability, characteristic, constraints/ quality factor.

* Feasible: The requirements can be realized within constraints(cost, technical, schedule) with acceptable risks.

* Verifiable: The requirement is structured and worded s.t it satisfied their client's requirements.

* Correct: The product meets the requirements or is accurate.

* Conformed: The requirement must be written in standard form.

##Requirements Language Criteria
(It covers mostly how to write a well-informed requirement)
To simplify:
	-The requirement should state "what is needed"
	-The requirement should satisfy what is needed for the system or product of interest. (Not in terms of design)
In terms of writing, requirements avoid broad and vague terms or wording. if using vague or broad terms it can result in inaccurate requirements that may generalize to many tasks. (and for cases such as and or, use multiple requirements rather than and/or)

##Requirement Attributes
To support requirements analysis, detailed requirements should have defined/descriptive attributes to identify requirements and to also understand and manage the requirements. 

* Identification: For requirements, each one should be uniquely identified ( e.g nametags, mnemonic, etc.) (reflects the relationship/ or can be separate from identification)
* Version Number: (indication of the version of the requirement). This is to make sure the correct version of the requirement is being implemented to prevent risks or any problems.
* Owner: the person that maintains the requirement and has a say in the requirements, approves changes, and reports the status of the requirement.
* Stakeholder Priority: The priority of each requirement should be identified. (rate it from High, Medium, or Low in terms of priority) Prioritization just indicates what requirements are candidates for alternative means to achieve the goal.
* Risk: a risk value is assigned to each requirement based on risk factors...They include:
* > * 			-characteristics
* > * 			-validation
* > * 			-verification
* > * 			-feasibility/attainability
* > * 			-(cost/schedule etc)
* Rationale: The rationale provides the reason that the requirements are needed and points to any supporting analysis, modeling, or objective evidence.
* Difficulty: The assumed difficulty for each requirement should be noted(from Easy to Difficult). 
* Type: Using types to provide attributes to different requirements it's easier to identify and categorize.
* Functional/Performance: Functional requirements describe the system and its elements functions or tasks it has to perform and performance is a type of attribute.
* Interface: Interface requirements are the definition of how the system will interact with the external (system/interface) or how the system elements w/in the system including human elements (internal interface). External interface requirements state characteristics required of the system, or software outside its environment.
* Process Requirements: They represent the stakeholders or users and these requirements are based on the contract or statement of work.
* Quality: (characteristics/features not pertaining to the system's function) in requirements. they should be included before initiating the requirements activities.
* Usability: Provide the basis for the design and evaluation of systems to meet user needs. Usability/Quality-in-Use requirements
* are developed in conjunction with or a part of the overall requirements specification of a system.
* Human Factor Requirements: The requirements focused on the interaction with human users in terms of performance, safety, effectiveness, efficiency, reliability, satisfaction(etc).



# Sample Requirement Statement


In order to promote data integrity <!--[condition]-->, the system <!--[subject]--> shall cache <!--[action]--> all unsaved data <!--[object]--> in a dedicated file on the system host <!--within 5 seconds of it being entered into the system--> <!--[constraint]-->.

## Characteristics of this individual requirement


- Necessary: This requirement defines a unique and essential aspect of the system not covered by other requirements. The example kinda sucks a lot! - remove this comment before posting-->
- Appropriate: This requirement does not specify unnecessary constraints and is written at the appropriate level for where the requirement applies.
- Unambiguous: This requirement has enough detail to clearly outline the intent.
- Complete: This requirement includes enough information to fully explain what is needed without outside information.
- Singular: This requirement refers to only one capability of the system and has only one constraint that can apply to it.
- Feasible: This requirement can be met within other system constraints and does not add unnecessary risk.
- Verifiable: This requirement has clearly defined completion conditions that can be tested and verified.
- Correct: This requirement accurately defines what is desired from the system.
- Conforming: This requirement uses the first syntax template from 29148-2018 5.2.4 Figure 1 - Examples of functional requirements syntax.

## Requirements language criteria

This requirement has clear descriptions and focuses exclusively on what needs to be done while also avoiding any vague terminology, therefore it meets all the criteria as given in 29148-2018 5.2.7.

## Requirements attributes

- Identification: Data-Save-1
- Stakeholder Priority: Medium
- Rationale: This requirement is intended to improve the ease of software use and enable quicker recovery from unexpected errors.
- Difficulty: Nominal
- Type: Product (the requirement is something the system needs to do), Functional (the requirement is something the system does rather than a quality of the system)