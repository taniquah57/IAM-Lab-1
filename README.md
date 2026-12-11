# IAM-Lab-
Access Management 

Created a fictional organization with staff in various departments 

<img width="622" height="357" alt="image" src="https://github.com/user-attachments/assets/51882da2-38f8-4d19-89de-e29b85367385" />



Along with this simulated scenario 

<img width="1792" height="368" alt="image" src="https://github.com/user-attachments/assets/9537c547-0d5f-44d3-8276-a25802e300d4" />


Created these tabs to organize the data 

<img width="687" height="57" alt="image" src="https://github.com/user-attachments/assets/780b9b07-30d4-4065-8e18-3e63a78dde2b" />


RBAC Matrix tab 

<img width="1001" height="397" alt="image" src="https://github.com/user-attachments/assets/992931c6-2739-45fd-98f2-c1bc15ff8cc5" />

Access Review tab

<img width="1641" height="442" alt="image" src="https://github.com/user-attachments/assets/bae81d11-a818-4977-8699-988009ebd605" />


## 3. Review Methodology

I started by looking at the employee directory to understand each employee's department and job title. From there, I used the RBAC matrix to determine which applications each person should have access to based on their role.

I then compared that information with the access employees currently had. When something didn't match, I documented the issue, explained why the access was a concern, and recommended what should be done to correct it.

I also considered situations where an employee changed departments or left the organization, since those changes can affect what access they should still have.

The findings were marked as pending because the recommended changes were documented but had not actually been made or verified.

## 4. Remediation and Verification

After reviewing the access, I documented the issues I found and what I recommended to correct them. This included removing access employees no longer needed, addressing permissions that were higher than necessary, and disabling an account that still belonged to a former employee.

Identifying the issue is only part of the process. Once the recommended changes are approved and made, someone would need to go back and check that the access was actually updated.

<img width="1543" height="387" alt="image" src="https://github.com/user-attachments/assets/6a876683-c152-4e90-975a-94ab3b976338" />


## 5. Privileged Identity Management (PIM) 

In the event of conditional privileges, I went to ID Governance, Privileged Identity Management

<img width="1467" height="730" alt="image" src="https://github.com/user-attachments/assets/2057edf6-5d76-4e3f-9ecb-c793d945f8e9" />

After that I selected Authentication Administrator as the function I want to restrict unlimited access to 

<img width="1471" height="601" alt="image" src="https://github.com/user-attachments/assets/8939d7df-e8de-4998-937d-c7d3741044da" />

Following that I selected Add Assignments and it took me to this page. However, due to permissions I am unable to add conditional privileges to Christopher in this simulation. 



<img width="1482" height="732" alt="image" src="https://github.com/user-attachments/assets/3df0ea8b-1119-4f51-8a21-99677f6748bc" />

## What I Learned

Through this project, I learned how organizations manage employee access based on job responsibilities using Role-Based Access Control (RBAC). I created an employee directory, developed an access matrix, and reviewed application permissions to identify unauthorized access, excessive privileges, and outdated permissions. I also explored Microsoft Entra ID and Privileged Identity Management (PIM) to better understand how administrative roles are assigned and how privileged access can be restricted.

## Key Takeaway

My biggest takeaway is that access management requires ongoing attention. Employees' access needs can change when they move between departments, take on new responsibilities, or leave an organization. It's important to regularly review permissions, follow the principle of least privilege, and make sure recommended changes are actually completed and verified. Documenting an issue is only the beginning; making sure it's resolved is just as important.


