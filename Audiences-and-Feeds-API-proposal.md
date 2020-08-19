This outlines a new API for user relationships and posting on Sweet, which I propose is built into the API restructure proposed by Kit.

The Audiences API will replace the current Relationships API and have a major knock-on effect - ideally a simplifying one - on the way posts on Sweet are created and displayed.

## 1. Outline of the current Relationships API

The Relationships API governs the ways in which users form connections, discover new content, moderate undesirable users, and see and create posts. A relationship is a database document which includes the following fields (with fields included for backwards compatibility omitted):

	{
	  fromUser: ObjectId(User), // The user creating the relationship (User A)
	  toUser: ObjectId(User), // The user receiving the relationship (User B)
	  type: String, // The type of relationship
	}

As can be seen, relationships are unidirectional and not automatically reciprocal. The possible relationship types are **follow**, **trust**, **flag**, and **mute**.

**Follow** relationships (User A follows User B) mean that `fromUser` sees `toUser`'s posts in their Home feed, as long as those posts are marked **public**. A follow relationship is created when `fromUser` clicks the 'Follow' button on a User's page.

**Trust** relationships (User A trusts User B) mean that `toUser` is able to see `fromUser`'s posts marked **private**. These can be seen on `fromUser`'s User feed, or on the `toUser`'s Home feed if they _also_ **follow** `fromUser`. A trust relationship is created when `fromUser` clicks the 'Trust' button on a User's page.

**Flag** relationships (User A has flagged User B) mean that `fromUser`, and any user who **follows** `fromUser`, _except_ `toUser`, see a small warning sign next to `toUser`'s username across the site. A flag relationship is created when `fromUser` clicks the 'Flag' button on a User's page.

**Mute** relationships (User A has muted User B) mean that `fromUser` can not see any posts or comments made by `toUser`, and a message appears on `toUser`'s User feed to that effect. A mute relationship is created when `fromUser` clicks the 'Mute' button on a User's page.

Alongside these relationships, posts can fall into one of two `visibility` types:

**Public** posts are visible to anyone on Sweet.

**Private** posts written by `fromUser` are visible to those users with whom `fromUser` has established a **trust** relationship.

## 2. Issues with the current Relationships API

There are a number of issues with the current API. As can be seen, some of the relationships go from `fromUser` to `toUser`, while others, although effectively made by `fromUser`, only affect `toUser`. Flag relationships are complex in that they effect relationships two levels deep, but no other relationships do. Also, the current post viewing code has to do a large number of reasonably time-consuming database calls to work out if posts can be seen by the requesting user, which will likely slow the site down when a larger number of people are using it. Finally, as a number of users have noted, the 'follow' and 'trust' levels do not provide enough granularity in terms of posting - some users expressed a desire to have a third, intimate circle of trust.

## 3. Outline of the new Audiences and Feeds API

Based on a conversation on Sweet about G+'s Circles feature, some users suggested changes to the current relationship logic, which I have developed and extended here.

### 3.1. Feeds

A Feed is a database document with the following fields:

	{
	  owner: ObjectId(User) // The owner of the feed
	  users: [ObjectId(User)] // An array of users included in this feed
	}

When a user is created, a Feed is also created for them, containing two users: themselves and SweetBot. They cannot remove themselves from their Feed. They can, of course, remove SweetBot (but why would they when it's so cute?). The Feed document directly governs whose posts appear in the Home feed. Only users in the `users` array appear in the `owner`'s Home feed. Other feeds on Sweet are a little different: a user's User feed is created on the fly as it is so simple, and the same goes for Tag feeds. These latter two feeds are non-editable.

An owner adds users to their Feed document by clicking the 'Follow' button (which could be renamed to 'Subscribe' or 'Add to Feed') on that User's page. They remove a User by clicking the 'Unfollow' button. There can also be a central 'Feed management' page, where an owner will be able to see and manage all the users currently in their Feed.

### 3.2. Posts

Post documents will have the following field added to them:

	{
	  ...
	  audience: [Enum('public', 'private', 'intimate')] // An array containing up to 3 audiences.
	  ...
	}

Posts can have between 1 and 3 audiences out of the set **public**, **private**, and **intimate**. If a post is marked **public**, it will _always_ also be marked **private** and **intimate**. If a post is marked **private**, it will _always_ also be marked **intimate**. If a post is marked **intimate**, it will _only_ be marked **intimate**.

|Post marked|Visible by Public audience|Visible by Private audience|Visible by Intimate audience|
|--|--|--|--|
|Public|Yes|Yes|Yes|
|Private|No|Yes|Yes|
|Intimate|No|No|Yes|

### 3.3. Audiences

An Audience is a database document with the following fields:

	{
	  type: Enum('private', 'intimate', 'flagged', 'muted'), // The audience type
	  owner: ObjectId(), // The owner of the audience (the emcee?)
	  users: [ObjectId()] // An array of users included in this audience
	}

Rather than relationships with a direction, these documents are collections, or circles, of users, each with a single owner.

All users on Sweet can see any post marked **public** at any time.

Users in an owner's **private** audience will be able to see the owner's posts marked **private** across the site. They won't automatically see them in their Home feed unless they've added the owner to their Feed document - they simply have a 'ticket' to this private show. A user is added to an owner's private audience when the owner clicks the 'Add this person to my Private audience' button on a user's page.

Similarly, users in an owner's **intimate** audience will be able to see the owner's posts marked **intimate** across the site. As above, they only see these posts in their Home feed if they add the owner to their Feed document. A user is added to an owner's private audience when the owner clicks the 'Add this person to my Intimate audience' button on a user's page.

There will also be an 'Audiences control panel' page where an owner can see and manage the users in their audiences.

A 'public audience' is implied by the existence of the Feed document, but I am not sure if we should necessarily draw attention to this.

### 3.4. Flagging and Muting

Flagging and muting require special consideration, as these are powerful tools which override the system proposed above. I feel like I haven't quite cracked how to integrate these tools elegantly into the proposed API.

Users in an owner's **flagged** audience will have a warning sign next to their name. This warning sign will only be visible to the audience owner and anyone who has the owner in their Feed document, _with the exception of the flagged user themselves_.

The posts and comments of an owner's **muted** audience will be filtered out of all three feeds (Home, User, and Tag) before any other processing occurs.