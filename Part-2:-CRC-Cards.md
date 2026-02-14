## User
| Responsibilities | Collaborators |
| --- | --- |
| Stores user information | |
| Request entry into a lottery | lotteryActivity |
| View entry status | Entry |
| Claim winnings | lotteryActivity, Notification |

## Event
| Responsibilities | Collaborators |
| --- | --- |
| Store event data | |
| Track status of event | |
| Provide event details to lottery system | Lottery |

## Lottery
| Responsibilities | Collaborators |
| --- | --- |
| Track status of lottery - ? | |
| Associate with an event | Event |
| Hold draw status - like just store ? | |
| Provide winner selection config | lotteryActivity |

## Entry
| Responsibilities | Collaborators |
| --- | --- |
| Link user to lottery | User, Lottery |
| Track entry time | |
| Track Win/Loss status | lotteryActivity |

## Notification
| Responsibilities | Collaborators |
| --- | --- |
| Notify winners | User |
| Notify losers | User |

## LotteryActivity
| Responsibilities | Collaborators |
| --- | --- |
| Validate entry requests | Lottery, User, Entry|
| Create entry | Entry |
| Prevent several entries to the same event | Entry, User |
| Winner selection | Entry, Lottery |
| Update entry statuses | Entry |
| Update lottery status | Lottery|
| Notify users | Notification, User |
