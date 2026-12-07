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













