_**Welcome to the WareFlow wiki!**_

# State Machine

![IMG_0471](https://github.com/tarekelakkaoui/WareFlow/assets/114815688/d67111fe-b686-472b-9d5a-24d1094da762)

<img width="1014" alt="Screenshot 2024-04-02 at 2 49 05 PM" src="https://github.com/tarekelakkaoui/WareFlow/assets/114815688/78fe088f-21c8-4397-86a8-2a40e3b44ab2">

## Explanation of self loop transitions
**Purpose of This Section:** This section is to list and explain the self loops of each state:

1. Self loops of Open state <br />
* assignOrder(WarehouseStaff staff, TimeEstimate timeEstimate, PriorityLevel priority, boolean requiresApproval) [!canBeAssigned(staff)]/{ rejectAssignOrder("Staff to assign does not exist.");} <br />
This self-loop transition makes sure that when we assign an order to a staff member that can’t be assigned an order, we don’t move into assigned state and stay in the open state. <br /> <br />
* startOrder()/{rejectStartOrder("Cannot start a shipment order which is open.");} <br />
This self-loop transition doesn’t allow calling startOrder() on open to change states, since startOrder() shouldn’t be called on an order that is still in its open state.  <br /> <br />
* completeOrder()/{rejectCompleteOrder("Cannot complete a shipment order which is open.");} <br />
This self-loop transition doesn’t allow calling completeOrder() on open to change states, since completeOrder() shouldn’t be called on an order that is still in its open state. <br /> <br />
* disapproveOrder(Date date, String description)/{rejectDisapproveOrder("Cannot disapprove a shipment order which is open.");} <br />
This self-loop transition doesn’t allow calling disaproveOrder() on open to change states, since disaproveOrder() shouldn’t be called on an order that is still in its open state. <br /> <br />
* approveShipment()/{rejectApproveShipment("Cannot approve a shipment order which is open.");} <br />
This self-loop transition doesn’t allow calling approveShipment() on open to change states, since approveShipment() shouldn’t be called on an order that is still in its open state. <br /> <br />

2. Self loops of Assigned <br />
* assignOrder(WarehouseStaff staff, TimeEstimate timeEstimate, PriorityLevel priority, boolean requiresApproval)/{rejectAssignOrder("The shipment order is already assigned.");} <br />
This self-loop transition doesn’t allow calling assignOrder() on assigned to change states, since assignOrder() shouldn’t be called on an order that is in its assigned state. <br /> <br />
* completeOrder()/{rejectCompleteOrder("Cannot complete a shipment order which is assigned.");} <br />
This self-loop transition doesn’t allow calling completeOrder() on assigned to change states, since completeOrder() shouldn’t be called on an order that is in its assigned state. <br /> <br />
* disapproveOrder(Date date, String description)/{rejectDisapproveOrder("Cannot disapprove a shipment order which is assigned.");} <br />
This self-loop transition doesn’t allow calling disapproveOrder() on assigned to change states, since disapproveOrder() shouldn’t be called on an order that is in its assigned state. <br /> <br />
* approveShipment()/{rejectApproveShipment("Cannot approve a shipment order which is assigned.");} <br />
This self-loop transition doesn’t allow calling approveShipment() on assigned to change states, since approveShipment() shouldn’t be called on an order that is in its assigned state. <br /> <br />

3. Self loops of InProgress <br />
* assignOrder(WarehouseStaff staff, TimeEstimate timeEstimate, PriorityLevel priority, boolean requiresApproval)/{rejectAssignOrder("Cannot assign a shipment order which is in progress.");} <br />
This self-loop transition doesn’t allow calling assignOrder() on InProgress to change states, since assignOrder() shouldn’t be called on an order that is in its InProgress state. <br /> <br />
* startOrder()/{rejectStartOrder("The shipment order is already in progress.");} <br />
This self-loop transition doesn’t allow calling startOrder() on InProgress to change states, since startOrder() shouldn’t be called on an order that is in its InProgress state. <br /> <br />
* disapproveOrder(Date date, String description)/{rejectDisapproveOrder("Cannot disapprove a shipment order which is in progress.");} <br />
This self-loop transition doesn’t allow calling disapproveOrder() on InProgress to change states, since disapproveOrder() shouldn’t be called on an order that is in its InProgress state. <br /> <br />
* approveShipment()/{rejectApproveShipment("Cannot approve a shipment order which is in progress.");} <br />
This self-loop transition doesn’t allow calling approveShipment() on InProgress to change states, since approveShipment() shouldn’t be called on an order that is in its InProgress state. <br /> <br />

4. Self loops of Completed <br />
* assignOrder(WarehouseStaff staff, TimeEstimate timeEstimate, PriorityLevel priority, boolean requiresApproval)/{rejectAssignOrder("Cannot assign a shipment order which is completed.");} <br />
This self-loop transition doesn’t allow calling assignOrder() on Completed to change states, since assignOrder() shouldn’t be called on an order that is in its Completed state. <br /> <br />
* startOrder()/{rejectStartOrder("Cannot start a shipment order which is completed.");} <br />
This self-loop transition doesn’t allow calling startOrder() on Completed to change states, since startOrder() shouldn’t be called on an order that is in its Completed state. <br /> <br />
* completeOrder()/{rejectCompleteOrder("The shipment order is already completed.");} <br />
This self-loop transition doesn’t allow calling completeOrder() on Completed to change states, since completeOrder() shouldn’t be called on an order that is in its Completed state. <br /> <br />

5. Self loops of Closed <br />
* startOrder()/{rejectStartOrder("Cannot start a shipment order which is closed.");} <br />
This self-loop transition doesn’t allow calling startOrder() on Closed to change states, since startOrder() shouldn’t be called on an order that is in its Closed state. <br /> <br />
* completeOrder()/{rejectCompleteOrder("The shipment order is already closed.");} <br />
This self-loop transition doesn’t allow calling completeOrder() on Closed to change states, since completeOrder() shouldn’t be called on an order that is in its Closed state. <br /> <br />
* disapproveOrder(Date date, String description)/{rejectDisapproveOrder("Cannot disapprove a shipment order which is closed.");} <br />
This self-loop transition doesn’t allow calling disapproveOrder() on Closed to change states, since disapproveOrder() shouldn’t be called on an order that is in its Closed state. <br /> <br />
* approveShipment()/{rejectApproveShipment("The shipment order is already closed.");} <br />
This self-loop transition doesn’t allow calling approveShipment() on Closed to change states, since approveShipment() shouldn’t be called on an order that is in its Closed state. <br /> <br />

## Explanation of transitions
**Purpose of This Section:** This section is to list and explain the other transitions:

* Transition from Open to Assigned: <br />
This transition makes sure that when we assign an order to a staff member that can be assigned an order, we move into the assigned state and leave the open state. <br /> <br />
* Transition from Assigned to InProgress: <br />
This transition ensures that the shipment order moves from its assigned state to its InProgress state <br /> <br />
* Transition from InProgress to Completed: <br />
This transition ensures that when completeOrder() is called and the specific shipment order requires approval, the order is completed and the shipment order moves from the InProgress state to the completed state. <br /> <br />
* Transition from InProgress to Closed: <br />
This transition ensures that when completeOrder() is called and the specific shipment order doesn’t require approval, the order is completed and the shipment order moves from the InProgress state to the closed state.<br /> <br />
* Transition from Completed to Closed: <br />
This transition ensures that the shipment order moves from its Completed state to its Closed state. <br /> <br />
* Transition from Completed to InProgress: <br />
This transition ensures that a shipment that is in its completed state and hasn’t been approved moves from its Completed state to its InProgress state. <br /> <br />

_Please refer to **WareFlowStates.ump** for more implementation details. <br />_



# Deliverable 1

## UML Diagram
![ECSE 223 Group 8 Deliverable 1 Final](https://github.com/McGill-ECSE223-Winter2024/ecse223-group-project-8/assets/121567317/f757032c-60ec-4eab-9db1-e3b432f8e22c)



## Notes on UML Diagram

**Purpose of This Section:** This section is used to document any notes we might have on: 
a) Noteworthy design decisions that we made.
b) Factors (implementations) that we will have to account for in future deliverables.

1. We must set the default password of the manager to "manager". This is left for the implementation.
2. The username of a client or employee cannot be changed once created; we can use the "immutable" keyword. This is left for the implementation.
3. We set name and phoneNumber as 'lazy' attributes because they are optional as per the description.
4. For dates in the UML diagram, we leave their type as string as done in class despite there existing a Date class in Java utils.
5. We don't use the player-role pattern to link User to (Manager, Employee, and Client) because we assume that if one person were to have multiple roles, they would have multiple accounts. This is reinforced by the fact that employee, manager, and client have different restrictions on username and password, meaning a user can't be all of them (or any two of them) at the same time. Allowing this would contradict these restrictions. Hence, we use a subclass, which does not allow this condition and yet does not limit our system.
6. The alpha-numeric (a-z, A-Z, 0-9) restriction on employee username is to be dealt with in implementation.
7. The reasons we leave the association between User and shipmentOrder rather than letting them be connected through the WareFlow system are as follows. **A)** We want to ensure that not two users can be associated to the creation of the same order, which may be possible through the system since the connection to the system is many (*) for both classes. **B)** Having this association is the safer choice and will not hurt in any case.
8. The reason we include slot and area as classes and link them with a composition rather than having them as attributes is that having them as attributes is too simplistic and does not capture the part-whole nature and the tied lifecycles of the slot and area concepts.
9. By linking SpecificContainer to strictly one slot, and knowing the slot corresponds to strictly one area (by the properties of composition), the system allows us to transitively determine also what area the SpecificContainer is in.
10. The reason we embed itemType inside the Container class (which is then part of an abstraction-occurrence pattern) is that, as per the description, each container can only carry one type of item. The reason we don't use an enum for it is that, as per the description, "TV", "smartphone", and "clothes" are merely examples of itemTypes and are not exhaustive. This is indicated by the use of phrases like "such as" and "for example".


