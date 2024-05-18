1. Add new ActionType to `ActionType.cs`:
```cs
// Assets/Scripts/Actions/ActionType.cs
public enum ActionType
{
    Move,
    Attack,
+    Follow,
}
```
2. Create new ActionData Class:
```cs
// Assets/Scripts/Actions/<Type>ActionData.cs
public class FollowActionData : ActionData
{
    public GameObject targetFollow;
    public FollowActionData(GameObject target)
    {
        this.targetFollow = target;
        actionType = ActionType.Follow;
    }
}
```
It is important to set the `actionType` in the constructor.

3. Create method in the SelectController to let all `selectedObjects` follow the clicked object:
```cs
// Assets/Scripts/SelectController.cs
private void FollowObject(Clickable clickable)
{
    // Loop through all selected objects
    foreach (Clickable selectedObject in selectedObjects)
    {
        // Get the lifeform component of the selected object
        if (selectedObject.GetComponent<Lifeform>() == null) continue;
        // Call the doAction method of the lifeform component with an FollowActionData object
        selectedObject.GetComponent<Lifeform>().doAction(new FollowActionData(clickable.gameObject));
    }
}
```
4. Call the `FollowObject` method:
```cs
private void HandleSelectedObjectsClick(Clickable clickable, Vector3 hitPoint)
{
    // Handle click when there are selected objects
    switch (clickable.TeamType)
    {
+       case TeamType.Friendly:
+            // Right Click on Friendly should follow the clicked object
+            FollowObject(clickable);
+            break;
        case TeamType.Enemy:
            AttackObject(clickable);
            break;
        case TeamType.Neutral:
            MoveObject(hitPoint);
            break;
        default:
            MoveObject(hitPoint);
            break;
    }
}
```

5. Now the new ActionType is getting called. To implement the behaviour go into your Lifeform child -in this case we will use the Squirrel - and implement a new method called `Follow`:
```cs
// Assets/Scripts/Updateable/Lifeforms/Animals/Squirrel
+ private void Follow(FollowActionData actionData)
+ {
+     Debug.Log("Squirrel should follow: " + actionData.targetFollow.transform.position);
+ }
```
6. Call the method from the `doAction` method:
```cs
// Assets/Scripts/Updateable/Lifeforms/Animals/Squirrel
public override void doAction(ActionData actionData)
{
    switch(actionData.actionType)
    {
        case ActionType.Attack:
            Attack((AttackActionData)actionData);
            break;
        case ActionType.Move:
            Move((MoveActionData)actionData);
            break;
+        case ActionType.Follow:
+            Follow((FollowActionData)actionData);
+            break;
        default:
            break;
    }
}
```