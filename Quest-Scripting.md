* [onDialogRegistration](#ondialogregistration)
* [onDialogStart](#ondialogstart)
* [onDialogProgress](#ondialogprogress)
* [onDialogComplete](#ondialogcomplete)
* [onQuestRegistration](#onquestregistration)
* [onQuestStart](#onqueststart)
* [onSimpleQuestProgress](#onsimplequestprogress)
* [onStagedQuestProgress](#onstagedquestprogress)
* [onQuestComplete](#onquestcomplete)
* [onQuestTurnIn](#onquestturnin)
* [createSimpleQuest](#createsimplequest)
* [createStagedQuest](#createstagedquest)
* [addQuestStages](#addqueststages)
* [addQuestObjectives](#addquestobjectives)
* [addQuestRequirements](#addquestrequirements)
* [addQuestRewards](#addquestrewards)
* [getQuestStages](#getqueststages)
* [getQuestObjectives](#getquestobjectives)
* [getQuestRequirements](#getquestrequirements)
* [getQuestRewards](#getquestrewards)
* [dialogObjective](#dialogobjective)
* [interactWithBlockObjective](#interactwithblockobjective)
* [killEntityObjective](#killentityobjective)
* [reachLocationObjective](#reachlocationobjective)
* [andRequirement](#andrequirement)
* [orRequirement](#orrequirement)
* [notRequirement](#notrequirement)
* [questRequirement](#questrequirement)
* [moneyRequirement](#moneyrequirement)
* [levelRequirement](#levelrequirement)
* [moneyReward](#moneyreward)
* [singleItemReward](#singleitemreward)
* [registerQuest](#registerquest)
* [registerDialogTree](#registerdialogtree)

## onDialogRegistration

### Signature: 
```javascript
 onDialogRegistration
```

## onDialogStart

### Signature: 
```javascript
 onDialogStart
```

## onDialogProgress

### Signature: 
```javascript
 onDialogProgress
```

## onDialogComplete

### Signature: 
```javascript
 onDialogComplete
```

## onQuestRegistration

### Signature: 
```javascript
 onQuestRegistration
```

## onQuestStart

### Signature: 
```javascript
 onQuestStart
```

## onSimpleQuestProgress

### Signature: 
```javascript
 onSimpleQuestProgress
```

## onStagedQuestProgress

### Signature: 
```javascript
 onStagedQuestProgress
```

## onQuestComplete

### Signature: 
```javascript
 onQuestComplete
```

## onQuestTurnIn

### Signature: 
```javascript
 onQuestTurnIn
```

## createSimpleQuest

### Signature: 
```javascript
SimpleQuest createSimpleQuest(String id, Text name, Text description, Integer version)
```

## createStagedQuest

### Signature: 
```javascript
StagedQuest createStagedQuest(String id, Text name, Text description, Integer version)
```

## addQuestStages

### Signature: 
```javascript
Boolean addQuestStages(StagedQuest stagedQuest, Stage[] stages)
```

## addQuestObjectives

### Signature: 
```javascript
Boolean addQuestObjectives(SimpleQuest simpleQuest, Objective[] objectives)
```

## addQuestRequirements

### Signature: 
```javascript
Boolean addQuestRequirements(Quest quest, Requirement[] requirements)
```

## addQuestRewards

### Signature: 
```javascript
Boolean addQuestRewards(Quest quest, Reward[] rewards)
```

## getQuestStages

### Signature: 
```javascript
Stage[] getQuestStages(StagedQuest quest)
```

## getQuestObjectives

### Signature: 
```javascript
Objective[] getQuestObjectives(Quest quest)
```

## getQuestRequirements

### Signature: 
```javascript
Requirement[] getQuestRequirements(Quest quest)
```

## getQuestRewards

### Signature: 
```javascript
Reward[] getQuestRewards(Quest quest)
```

## dialogObjective

### Signature: 
```javascript
Objective dialogObjective(String treeId, Integer dialogNode, Text description)
```

## interactWithBlockObjective

### Signature: 
```javascript
Objective interactWithBlockObjective(BlockState blockState, Location<World> location)
```

## killEntityObjective

### Signature: 
```javascript
Objective killEntityObjective(String entityName, Integer amount)
```

## reachLocationObjective

### Signature: 
```javascript
Objective reachLocationObjective(Location<World> location, Text name, Double radius)
```

## andRequirement

### Signature: 
```javascript
Requirement andRequirement(Requirement requirement, Requirement requirement2)
```

## orRequirement

### Signature: 
```javascript
Requirement orRequirement(Requirement requirement, Requirement requirement2)
```

## notRequirement

### Signature: 
```javascript
Requirement notRequirement(Requirement requirement)
```

## questRequirement

### Signature: 
```javascript
Requirement questRequirement(String questId)
```

## moneyRequirement

### Signature: 
```javascript
Requirement moneyRequirement(Double amount, Currency currency)
```

## levelRequirement

### Signature: 
```javascript
Requirement levelRequirement(Integer level)
```

## moneyReward

### Signature: 
```javascript
Requirement moneyReward(Double amount, Currency currency)
```

## singleItemReward

### Signature: 
```javascript
Reward singleItemReward(ItemStack itemStack)
```

## registerQuest

### Signature: 
```javascript
Boolean registerQuest(Quest quest)
```

## registerDialogTree

### Signature: 
```javascript
 registerDialogTree
```


