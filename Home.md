# Components Inventory

A database of all components in inventory.

## How do I add the same component to different categories?

***NOTE***: This is different from pressing **Add New Component to Inventory**

1. Select your components
2. Right click
3. Press **Add to XYZ**.

This will ensure your component will always have the same information across all categories except for unit quantity, which is unique to each category.

![image](https://github.com/user-attachments/assets/01ca2f31-f530-4ffa-917e-57e73c1c4951)

# Laser Cut Inventory

A database of all laser cut parts in inventory.

## How do I add the same laser cut parts to different categories?

1. Select your parts
2. Right click
3. Press **Add to XYZ**.

![image](https://github.com/user-attachments/assets/9ee80fd0-ce2b-48c8-a41f-26ba3e9d5c5a)

This will ensure your component will always have the same information accross all categories except for unit quantity, which is unique to each category.

# Purchase Orders

## How do I add a purchase order template?

Look for **Purchase Orders** on the main toolbar, then press **Add Purchase Order Template**

![image](https://github.com/user-attachments/assets/e3d81098-54bb-48a4-a536-b0714b449d85)

You will be prompted to select a .xlsx file.

## Where are my templates saved?

Look for **Purchase Orders** on the main toolbar, then press **Open Folder**
![image](https://github.com/user-attachments/assets/d71fb878-3e83-4022-a2f4-6fb020909392)

# Job Planner & Job Quoter

## How do I plan a job?

To edit a job within Job Planner the job's status needs to be set to **Planning**.

## How do I quote a job?

To view a job within Job Quoter the job's status needs to be set to either **Quoting** or **Quoted**.

## What is the difference between planning and quoting a job?

Jobs have to be created inside **Job Planner** because assemblies and laser cut parts need to have a flow tag. Quoting a job is not required provided all laser cut parts already exist in **Laser Cut Inventory**. (If a part does not exist in the inventory, the row will be highlighted with a red color)

## How does a laser cut part get added to laser cut inventory?
You need to load a nest that contains said part to update its information and then the job needs to be run through workspace. Each process (flow tag) in **Settings > Edit Flow Tags** has a **Add to inventory** [(image)](https://github.com/user-attachments/assets/837f4ba3-a6ac-42ca-bb11-278ce9f39c55) and **Remove from inventory** 
[(image)](https://github.com/user-attachments/assets/26839dfd-54dc-48a7-bb92-4bc2f48db9cd) checkbox which dictates when a laser cut part is added or removed from the inventory.

![image](https://github.com/user-attachments/assets/5228b67c-f556-4714-bd7b-ff3a28ff5210)

## What are templates used for?

Typically a job marked as template signifies its ready to be used in **Workspace**; That is, its planned and quoted already.

You can only send a job into workspace if and only if (1) the job is a template and (2) your currently viewing the job.

## How do I add a picture to a component?

Copy the image your clipboard, then select the component you want to add an image to and press Ctrl + V.