Que.1. How many users are active?

[
{
$match: {
isActive: true
}
},
{
$count: 'activeUsers'
}
]

Que.2. What is the average age of all users?
[
{
$group: {
_id: null,
avgAge: {$avg: "$age"}
}
}
]

Que.3. List the top 5 most common favorite fruits amoung user

[
{
$group: {
_id: "$favoriteFruit",
count: {
$sum: 1
}
}
},
{
$sort: {
count: -1
}
}
]

Que.4. Find the total number of male and females?

[
{
$group: {
_id: "$gender",
count: {
$sum: 1
}
}
}
]

Que.5. Which country has th highest numbers of registered users?

[
{
$group: {
_id: "$company.location.country",
users: {
$sum: 1
}
}
},
{
$sort: {
users: -1
}
},
{
$limit: 1
}
]

Que.6. List all unique eye colors present in the collection?

[
{
$group: {
_id: "$eyeColor",
}
}
]

Que.7. What is the average number of tags per user?

Options 1

[
{
$unwind: "$tags"
},
{
$group: {
_id: "$_id",
numberOfTags: {$sum: 1}
}
},
{
$group: {
_id: "null",
averageNumberOfTags: {$avg: "$numberOfTags"}
}
}
]

Option 2

[
{
$addFields: {
      numberOfTags: {
        $size: {$ifNull: ["$tags", []]}
      }
    }
  },
  {
    $group: {
      _id: null,
      averageNumberOfTags: {$avg: "$numberOfTags"}
}
}
]

Que.8. How many users have 'enum' as one of their tags?

[
{
$match: {
tags: "enim"
}
},
{
$count: 'userWithEnimTag'
}
]

Que.9. What are the names and age of users who are inactive and have "velit" as a tag?

[
{
$match: {
isActive: false,
tags: "velit"
}
},
{
$project: {
name: 1,
age: 1
}
}
]

Que.10. How many users have a phone number starting with '+1 (940)'?

[
{
$match: {
"company.phone": /^\+1 \(940\)/
}
},
{
$count: 'usersWithSpecialPhoneNumber'
}
]

Que.11. Who has registered the most recently?

[
{
$sort: {
registered: -1
}
},
{$limit: 4},
//extra information
{
$project: {
name: 1,
registered: 1,
favoriteFruit: 1
}
}
]

Que.12. Categorize users by their favorite fruit?

[
{
$group: {
_id: "$favoriteFruit",
users: { $push: "$name" }
}
}
]
Que.13. How many users have 'ad' as the second tag in their list of tags?

[ // match is user for filter
{
$match: {
"tags.1": "ad"
}
},
{
$count: 'secondTagAd'
}
]

Que.14. Find users who have both 'enim' and 'id' as their tags.

[
{
$match: {
tags: {
$all: ["enim", "id"]
}
}
}
]

Que.15. List all companies located in the USA with their corresponding user count?

[
{
$match: {
"company.location.country": "USA"
}
},
{
$group: {
_id: "$company.title",
userCount: {
$sum: 1
}
}
}
]

Que.16. lookup based question

[
{
$lookup: {
      from: "authors",
      localField: "author_id",
      foreignField: "_id",
      as: "author_details"
    }
  },
  {
    $addFields: {
      author_details: {
        $arrayElemAt: ["$author_details", 0]
}
}
}
]

Notes:-
🔥 MongoDB Aggregation — Quick Notes

👉 Filter karna ho → $match

👉 Category-wise / group-wise result chahiye → $group

👉 Documents ki total quantity chahiye → $count

👉 Numbers ka total/addition chahiye → $sum

👉 Average nikalna ho → $avg

👉 Sabse chhoti value chahiye → $min

👉 Sabse badi value chahiye → $max

👉 Array ko individual documents mein todna ho → $unwind

👉 Do collections ko join karna ho → $lookup

👉 Array se specific element nikalna ho → $arrayElemAt

👉 Naya field add/modify karna ho → $addFields

👉 Sirf required fields dikhane hain → $project

👉 Result ko sort karna ho → $sort

👉 Sirf first/limited documents chahiye → $limit

👉 Starting ke documents skip karne hain → $skip

👉 Duplicate values hata kar array banana ho → $addToSet

👉 Values ko array mein collect karna ho → $push
