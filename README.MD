# Execise 10 (mongodb)

# Number of students Above 85 and their averages

```mongodb
db.students.aggregate([
  { $unwind: "$courses" },
  { $match: { "courses.score": { $gt: 85 } } },
  {
    $group: {
      _id: "$courses.title",
      total: { $sum: 1 },
      avgScore: { $avg: "$courses.score" }
    }
  },
  {
    $project: {
      _id: 0,
      course: "$_id",
      total: 1,
      avgScore: { $round: ["$avgScore", 2] }
    }
  },
  { $sort: { total: -1 } }
])

#Out Put data

 [
  { course: "Node.js", total: 7, avgScore: 95.71 },
  { course: "React", total: 5, avgScore: 93.2 },
  { course: "MongoDB", total: 4, avgScore: 92.75 },
  { course: "TypeScript", total: 4, avgScore: 95.5 },
  { course: "Express", total: 2, avgScore: 88.5 }
]


