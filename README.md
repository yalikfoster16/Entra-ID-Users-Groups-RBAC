# Entra-ID-Users-Groups-RBAC
This project demonstrates RBAC and identity governance in a Microsoft Entra ID tenant for the fictional Foster Technologies. Building on Lab 1, it covers built-in role assignments, delegated administration with Administrative Units, dynamic group membership, and group-based licensing, applying least-privilege and lifecycle automation.


---
### Tools and Technology
- Microsoft Entra ID (cloud-native tenant)
- Microsoft Entra Admin Center
- Microsoft Entra ID Roles and Administrators
- Microsoft Entra ID Administrative Units
- Microsoft Entra ID Dynamic Groups
- Microsoft 365 Admin Center (Group-Based Licensing)


---
### Part 1: Role-Based Access Control
Built-in Entra ID roles grant users specific administrative permissions across the tenant. Assigning distinct roles to different users based on their function — rather than granting broad access to everyone — demonstrates least-privilege role selection, a core IAM governance principle.

1: In the Entra ID dropdown select Roles & Admins

2: Find and select User Administrator then select Add Assignments

3: Select John Smith then Add

<img width="1911" height="980" alt="1 Role-Based Access Control" src="https://github.com/user-attachments/assets/91bafef2-a7b7-4367-8737-5408affbc10f" />

4: Select the Roles & Admins tab then select Helpdesk Administrator

5: Select + Add Assignments then select Bruce Wayne then Add

<img width="1895" height="981" alt="4 Confirming role is assigned to Bruce Wayne" src="https://github.com/user-attachments/assets/b42b583c-ef36-4712-9a40-96a32aed874d" />


---
### Part 2: Administrative Units
Administrative Units limit administrative roles to a defined set of users rather than the whole tenant. When combined with a role-assignable group, role access is managed through group membership and stays contained within the unit, which makes delegation easier to scale.

1: In the Entra ID dropdown select Roles & Admins

2: Select the Admin Units tab the press Add

3: Create an Administrative Unit with the following information then Create:
- Name: AU-IT-Department
- Description: Scoped Administrative Unit for IT Department Users

<img width="1891" height="978" alt="5 Administrative Units" src="https://github.com/user-attachments/assets/42fdcadc-055b-4de0-aa6a-b27f20bee07f" />

4: On the Admin Units page select AU-IT-Department then select Add Member

5: Choose John Smith, Bruce Wayne, and Peter Parker then press Select

<img width="1907" height="982" alt="6 (Administrative Units) - Members added" src="https://github.com/user-attachments/assets/bf65c9d4-9b82-492c-b3c4-fc58d61ee97b" />

6: In the Entra ID dropdown select Groups then New Group

7: Create a group with the following information then select Create:
- Group Type: Security
- Group Name: RG-Helpdesk-Admins
- Microsoft Entra Roles can be Assigned to the Group: Yes
- Members: Peter Parker

<img width="1902" height="986" alt="7  (Administrative Units) - New group called RG-HelpDesk-Admins being created" src="https://github.com/user-attachments/assets/529e1546-3771-4f87-9d02-d222d51a3a61" />

8: In the Entra ID dropdown select Roles & Admins

9: Select Helpdesk Administrator Then Add Assignments

10: Press the Groups tab then select RG-Helpdesk-Admins then press Add

<img width="1897" height="1001" alt="8 (Administrative Units) - Group is added to the role" src="https://github.com/user-attachments/assets/03225294-1fe7-4fb2-b7cf-3221af5fd14a" />

11: In the Entra ID dropdown select Users then select Peter Parker

12: Select the Assigned Roles tab and confirm the Helpdesk Administrator role appears

<img width="1896" height="981" alt="Screenshot 2026-12-04 150254" src="https://github.com/user-attachments/assets/f1f65356-f1a8-4809-a852-ee9ccc4c3ee1" />


---
### Part 3: Dynamic Groups
Dynamic groups automatically manage membership based on rules evaluated against user attributes, rather than requiring manual add/remove actions. This eliminates administrative overhead and ensures group membership stays accurate as user attributes (such as department) change over time.

1: In the Entra ID dropdown select Groups then open the All Groups tab then press New Group

2: Create a Group with the following information:
- Group Type: Security
- Group Name: DG-IT-Department
- Dynamic Group: Auto-Populated by Department Attribute
- Membership Type Dynamic User

<img width="1902" height="981" alt="9 Dynamic Groups" src="https://github.com/user-attachments/assets/744e6227-cbe6-4ce9-96d8-f1112618f73f" />

3: Click Add Dynamic Query

4: Then configure a Rule using the following information
- Property: Department
- Operator: Equals
- Value: IT

<img width="1916" height="972" alt="10 making a dynamic query" src="https://github.com/user-attachments/assets/6dcbbd34-baee-466a-8ff1-bc143ed1d097" />

5: Press save then Create

6: On the Groups page select the DG-IT-Department group then open the Members tab

7: Confirm John Smith, Peter Parker, and Bruce Wayne appear on the Direct Members page

<img width="1887" height="982" alt="11 (Dynamic Groups) Confirming that all my IT guys are in this dynamic group based on the attritbutes" src="https://github.com/user-attachments/assets/584a5765-719d-452f-9797-7cebc59789ab" />


---
### Part 4: Group-Based Licensing 
Group-based licensing allows licenses to be assigned once at the group level rather than individually to each user. Members of the group automatically inherit the license, streamlining license management and ensuring consistent license assignment across a department or team.

1: In the Entra ID dropdown select Groups then open the All Groups

2: Select the SG-IT-Staff group then open the Members tab then Add Members

3: Add Bruce Wayne then press Select

<img width="1897" height="973" alt="Screenshot 2026-12-07 150239" src="https://github.com/user-attachments/assets/28c04c65-ac20-4139-8a38-82948e06198f" />

4: In the SG-IT-Staff group open the licenses page then press the Go to M365 Admin Center link

5: Open the Groups dropdown on the left side of the screen then select All Groups

6: Open the Security Groups tab then select the SG-IT-Staff group

7: Go to the Licenses and Apps tab then check Microsoft Entra ID P2 then Save Changes then Save

<img width="1911" height="976" alt="12 Group-Based Licensing" src="https://github.com/user-attachments/assets/e5dfd44f-7c06-4eee-8131-7193bb00e1d9" />

8: In the Entra ID dropdown select User

9: Select Bruce Wayne then open the Licenses tab

10: Confirm the Microsoft Entra ID P2 license appears

<img width="1911" height="982" alt="13 Confirming licenses are there" src="https://github.com/user-attachments/assets/71a5bced-5f32-4af5-87cf-9de082772c4a" />


---
### Takeaways

- Least privilege starts with picking the right role. Assigning User Administrator to John Smith and Helpdesk Administrator to Bruce Wayne gives each person only the permissions their function needs, instead of broad access for everyone.

- Administrative Units scope a role to a defined set of users. A role assigned at the tenant level applies to everyone, while AU-IT-Department limits administration to the IT department users. That is delegated administration.

- Assign roles to groups, not individuals. RG-Helpdesk-Admins is a role-assignable group, so Peter Parker inherited Helpdesk Administrator through membership. Granting or removing access becomes a group membership change, and role access stays easy to audit.

- Dynamic groups tie access to user attributes. DG-IT-Department uses the rule Department Equals IT, so John, Peter, and Bruce were added automatically. Membership stays accurate as attributes change, but only if the underlying attribute data is clean.

- License once at the group level. Assigning Microsoft Entra ID P2 to SG-IT-Staff means anyone added to the group, like Bruce Wayne, inherits the license automatically. This keeps licensing consistent and simplifies onboarding and offboarding.

- Structure comes before automation. Lab 1's users and department groups made this lab possible. Roles, AUs, dynamic rules, and licensing all depend on well-organized identities.


---
### What I learned 

- How to assign built-in Entra ID roles to users and verify the assignments

- How to choose between User Administrator and Helpdesk Administrator based on job function

- How to create an Administrative Unit and add members to scope administration

- How to create a role-assignable security group and assign it to an Entra role

- How to confirm inherited roles on a user's Assigned Roles tab

- How to create a dynamic user group with a membership rule based on the Department attribute

- How to verify automatic membership on the group's Members page

- How to add members to a security group and assign a license to the group through the Microsoft 365 Admin Center

- How to confirm a group-assigned license on a user's Licenses tab


---

















