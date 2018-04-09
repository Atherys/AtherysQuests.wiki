# Adding a Dialog to an Entity

A DialogTree can be attached to just about any entity. When a player right clicks on an entity with an attached dialog, they will begin a conversation which will lead them down the tree to one of the end nodes.

A dialog must first be registered with the DialogManager prior to being attached to an entity. This is done by creating the dialog using the DialogTree builder ( and DialogNode builder ), and then using the DialogManager#registerDialog(Dialog) method.

Once registered, to attach a Dialog tree to an entity, you must simply execute the command `setdialog <dialogId>` while aiming at the entity. At the moment, any entity can have a dialog attached to it.

# Adding a Quest to a Dialog

Adding a quest to a dialog happens during the building process of the dialog. An end-node may have a quest attached.

The quest has to be registered with the QuestManager prior to being added to a dialog. Currently, a quest is created by inheriting either SimpleQuest or StagedQuest and using the methods of those classes to add Requirements/Objectives/Rewards.

Once created, the new quest class should be registered with the QuestTypeAdapterFactory from GsonUtils to ensure proper serialization/deserialization of the quest data. This is done using GsonUtils.