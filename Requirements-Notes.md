# General Requirement Statement Notes
Requirements can be classified on a number of dimensions. Examples include the following:

Whether the requirement is functional or nonfunctional.
Whether the requirement is derived from one or more high-level requirements or an emergent property or is being imposed directly on the software by a stakeholder or some other source.
Whether the requirement is on the product or the process. Requirements on the process can constrain the choice of contractor, the software engineering process to be adopted, or the standards to be adhered to.
The requirement priority. The higher the priority, the more essential the requirement is for meeting the overall goals of the software. Often classified on a fixed-point scale such as mandatory, highly desirable, desirable, or optional, the priority often has to be balanced against the cost of development and implementation.
The scope of the requirement. Scope refers to the extent to which a requirement affects the software and software components. Some requirements, particularly certain nonfunctional ones, have a global scope in that their satisfaction cannot be allocated to a discrete component. Hence, a requirement with global scope may strongly affect the software architecture and the design of many components, whereas one with a narrow scope may offer a number of design choices and have little impact on the satisfaction of other requirements

## Product and Process Requirements
A product requirement is a need or constraint on the software to be developed (for example, “The software shall verify that a student meets all prerequisites before he or she registers for a course”).

A process requirement is essentially a constraint on the development of the software (for example, “The software shall be developed using a RUP process”).

## Functional and Nonfunctional Requirements
Functional requirements describe the functions that the software is to execute; for example, formatting some text or modulating a signal. They are sometimes known as capabilities or features. A functional requirement can also be described as one for which a finite set of test steps can be written to validate its behavior.

Nonfunctional requirements are the ones that act to constrain the solution. Nonfunctional requirements are sometimes known as constraints or quality requirements. They can be further classified according to whether they are performance requirements, maintainability requirements, safety requirements, reliability requirements, security requirements, interoperability requirements, or one of many other types of software requirements (see Models and Quality Characteristics in the Software Quality KA).

## Requirements Construct
A requirement is a statement that translates or expresses a need and its associated constraints and conditions. A requirement is the basis of the project and should include a subject and a verb. (ISO p. 10 5.2.4)

## Characteristics of individual requirements
Each stakeholder, system, and system element requirement shall possess the following characteristics.
* Necessary
* Appropriate
* Unambiguous
* Complete
* Singular
* Feasible
* Verifiable
* Correct
* Conforming

(ISO p. 13 5.2.5)

## Requirements language criteria
As part of the iterative and recursive application of the requirements, architecture, and design processes, we allocate and decompose requirements through the levels of the system. (ISO p. 14 5.2.7)

## Requirements attributes
To support requirements analysis, well-formed requirements should include descriptive attributes
defined to assist in identifying relevant requirements and to help in understanding and managing the
requirements. The attribute information should be associated with the requirements in the selected
requirements repository. 
(ISO p. 14 5.2.8)

# Sample Requirement Statment
Example project requirement: "While a user is logging into the system, the system shall log every username that has been inputted in order to log in".
## Characteristics of this individual requirement

* Necessary. It is necessary in order to have a level of accountability for keeping track of every person that logs in.
* Appropriate. It is appropriate as it does not get in the way of a normal user that would simply like to interact with the system as everything is done under the UI.
* Unambiguous. It is a clear requirement that distinguishes where it should be implemented and for what purpose.
* Complete. This requirement sufficiently describes the necessary capability, characteristic, constraint
or quality factor to meet the entity's needs without needing other information to understand the
requirement.
* Singular. This requirement is for a single feature and is not asking for multiple features. 
* Feasible. This requirement is inexpensive and should not take too much time.
* Verifiable. This requirement is structured and worded such that its realization can be proven
(verified) to the customer’s satisfaction.
* Correct. This requirement fits the project description.
* Conforming. This requirement follows requirement guidelines.

## Requirements language criteria
My example requirement abides by all rules in requirement language criteria as it is not vague, subjective, or has any loopholes. It simply logs every username inputted into the login in order to keep track of who logged into the system.
## Requirements attributes
Identification: It must be uniquely identified so that it can be subjected to software configuration management over the entire life cycle of the feature and of the software. UserNameLogInAtm
Stakeholder Priority: It must have a priority rating to enable tradeoffs in the face of finite resources and a status value to enable project progress to be monitored. Priority: Medium
Type: Identify and justify whether your requirement is a product requirement or a process requirement. Identify and justify if your requirement is a functional requirement or a nonfunctional requirement. 
My requirement is a functional product requirement.
