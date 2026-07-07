## Application / Service Layer

### QuestService

Responsibilities:

- Coordinates quest-related workflows that affect multiple domain objects
- Completes milestones by asking the correct Milestone to complete itself
- Sends earned XP to DeveloperProfile
- Adds completion-related Activity entries to ActivityLog
- Keeps controllers thin
- Keeps domain objects focused on their own rules

# Domain Model

## DeveloperProfile

Responsibilities:

- Stores total lifetime XP
- Receives earned XP
- Determines current level from total XP

## QuestLog

Responsibilities:

- Owns the collection of quests
- Adds new quests
- Removes quests
- Finds quests
- Filters quests by status
- Calculates overall quest log statistics


## Quest

Responsibilities:

- Stores quest title and description
- Owns its milestones
- Adds milestones
- Removes milestones
- Calculates its own progress
- Determines its status from milestone progress

## Milestone

Responsibilities:

- Stores milestone text
- Stores XP value
- Tracks whether it is complete
- Tracks whether its XP has already been awarded
- Completes itself and returns XP earned
- Reopens itself without removing earned XP

DeveloperProfile
├── QuestLog
│   └── Quest[]
│       └── Milestone[]
└── ActivityLog
    └── Activity[]

QuestService
└── Coordinates workflows involving the domain objects above