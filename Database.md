# Overview
This database, named communicraft, is designed to support a platform where users can collaborate on various creative projects. It stores information about users, projects, comments, ideas, invitations, materials, ratings, tasks, tools, and user preferences.

You can find the database in our GitHub repository `communicraft.sql`

# Tables
> **user:** Stores information about users registered on the platform.
> > **Columns:** `userID`, `userName`, `email`, `password`, `skill`, `admin`
> > > **Notes:** `admin` column is a flag to indicate if the user is an admin or a normal user(0 for normal user,1 for admin)


***
> **project:** Stores information about projects.
> > **Columns:** `projectID`, `projectName`, `groupSize`, `material`, `category`, `status`, `description`

***
> **user_project:** Associates users with projects they are involved in.
> > **Columns:** `dummy_userProject`, `projectID`, `userID`

***


>  **comments:** Stores comments made by users on projects.
> > **Columns:** `commentID`, `projectID`, `userID`, `comment`, `timestamp`
> > > **Notes:** `timestamp` column is used to show the time of the comment

***

> **ideas:** Stores ideas proposed by users for projects.
 > >  **Columns:** `ID`, `describtion`, `projectID`

***

> **invitations:** Stores invitations sent by users for project collaboration.
> > **Columns:** `id`, `sender_id`, `recipient_id`, `type`, `status`, `message`, `isRead`
> > > **Notes:** `status` column is for the status of the invitation (pending,accepted,declined),`isRead` column is a flag to indicate if the user read the invitation or not(0 for read,1 for not read)

***

> **materials:** Stores information about materials used in projects.
> > **Columns:** `id`, `name`, `unit_price`, `quantity_available`, `userID`

***



> **ratings:** Stores ratings given by users to projects.
> > **Columns:** `ratingID`, `projectID`, `userID`, `rating`

***

> **task:** Stores tasks associated with projects.
> > **Columns:** `taskID`, `taskTitle`, `description`, `projectID`, `userID`, `status`

***

> **tools:** Stores information about tools used in projects.
> > **Columns:** `id`, `name`, `unit_price`, `quantity_available`, `userID`

***


> **user_favproject:** Stores users' favorite projects.
> > **Columns:** `dummy`, `projectID`, `userID`



# Relationships

* Tables are connected through foreign key relationships to maintain data integrity.

* Users can comment on projects (comments table).

* Users can propose ideas for projects (ideas table).

* Users can send and receive invitations for project collaboration (invitations table).

* Projects can be rated by users (ratings table).

* Projects can have associated tasks (task table).

* Users can manage materials and tools for projects (materials and tools tables).

* Users can favorite projects (user_favproject table).

* Users can be associated with projects they are involved in (user_project table).

# Indexes and Constraints
* Primary keys and indexes are defined to optimize data retrieval and enforce uniqueness.

* Foreign key constraints are established to maintain referential integrity among related tables.