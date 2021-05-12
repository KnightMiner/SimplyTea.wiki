Below is a config that adds drink stats for Tough as Nails, until I get around to adding proper API support:

### 1.12

```
[
  {
    "item": {
      "name": "simplytea:cup_tea_black",
      "metadata": 0
    },
    "thirst": 3,
    "hydration": 0.6,
    "poisonChance": 0.0
  },
  {
    "item": {
      "name": "simplytea:cup_tea_black",
      "metadata": 1
    },
    "thirst": 3,
    "hydration": 0.6,
    "poisonChance": 0.0
  },
  {
    "item": {
      "name": "simplytea:cup_tea_green",
      "metadata": 0
    },
    "thirst": 4,
    "hydration": 0.8,
    "poisonChance": 0.0
  },
  {
    "item": {
      "name": "simplytea:cup_tea_green",
      "metadata": 1
    },
    "thirst": 4,
    "hydration": 0.8,
    "poisonChance": 0.0
  },
  {
    "item": {
      "name": "simplytea:cup_tea_floral",
      "metadata": 0
    },
    "thirst": 3,
    "hydration": 0.5,
    "poisonChance": 0.0
  },
  {
    "item": {
      "name": "simplytea:cup_tea_floral",
      "metadata": 1
    },
    "thirst": 3,
    "hydration": 0.5,
    "poisonChance": 0.0
  },
  {
    "item": {
      "name": "simplytea:cup_tea_chamomile",
      "metadata": 0
    },
    "thirst": 4,
    "hydration": 0.6,
    "poisonChance": 0.0
  },
  {
    "item": {
      "name": "simplytea:cup_tea_chamomile",
      "metadata": 1
    },
    "thirst": 4,
    "hydration": 0.6,
    "poisonChance": 0.0
  },
  {
    "item": {
      "name": "simplytea:cup_tea_chai",
      "metadata": 0
    },
    "thirst": 2,
    "hydration": 0.6,
    "poisonChance": 0.0
  },
  {
    "item": {
      "name": "simplytea:cup_tea_chai",
      "metadata": 1
    },
    "thirst": 2,
    "hydration": 0.6,
    "poisonChance": 0.0
  },
  {
    "item": {
      "name": "simplytea:cup_cocoa",
      "metadata": 0
    },
    "thirst": 4,
    "hydration": 0.5,
    "poisonChance": 0.0
  },
  {
    "item": {
      "name": "simplytea:cup_cocoa",
      "metadata": 1
    },
    "thirst": 4,
    "hydration": 0.5,
    "poisonChance": 0.0
  }
]
```

### 1.16

```
	[[drink_options.drink_entries]]
		poison_chance = 0
		thirst = 2
		hydration = 0.4
		location = "simplytea:cup_tea_black"
    
	[[drink_options.drink_entries]]
		poison_chance = 0
		thirst = 3
		hydration = 0.4
		location = "simplytea:cup_tea_green"
    
	[[drink_options.drink_entries]]
		poison_chance = 0
		thirst = 2
		hydration = 0.5
		location = "simplytea:cup_tea_floral"
    
	[[drink_options.drink_entries]]
		poison_chance = 0
		thirst = 2
		hydration = 0.6
		location = "simplytea:cup_tea_chai"
    
	[[drink_options.drink_entries]]
		poison_chance = 0
		thirst = 3
		hydration = 0.7
		location = "simplytea:cup_tea_chorus"
    
	[[drink_options.drink_entries]]
		poison_chance = 0
		thirst = 2
		hydration = 0.3
		location = "simplytea:cup_cocoa"
```