## The Register

We needed to register the nib in code.

```swift
tableView.register(UINib(nibName:"RecipeTableViewCell", bundle: nil), forCellWithReuseIdentifier: "reuseidentifier")
```

## Other XIB file issues

* For UITableViewCell subclasses the root object is a Table View Cell and gets the custom class. **Not the File's Owner".
* The root object must be a Table View Cell object. I saw some cases where this was a UIView.

## Automatic Cell Heights

In ```viewDidLoad``` you need this setup:

```swift
tableView.estimatedRowHeight = 100
tableView.rowHeight = UITableViewAutomaticDimension
```

In the XIB:

* You need to have vertical constraints from top to bottom, including below the bottommost view and the view container.
* You need to set at least one ```UILabel``` (the ingredients in this case) to have 0 rows.
* You may need to set hugging priorities to indicate which view can grow.
* We did not need the nested ```UIView``` inside the ```UITableViewCell``` as we did in the Periodic Collection View of the Elements project.