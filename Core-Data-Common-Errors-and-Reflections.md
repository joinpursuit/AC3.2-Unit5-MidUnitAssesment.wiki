## Errors

A very common cause of crashing was trying to access ```fetchedResultsController``` in the delegate methods before it was initialized. And this was caused by this line in ```viewDidLoad```:

```swift
self.tableView.tableHeaderView = searchBar
```

That caused a trigger of the delegate methods in the middle of viewDidLoad, which we haven't seen before. There were two fixes to this. First, the initialization of fetchedResultsController could have been moved above the setting of the tableHeaderView. Or optional binding/handling could be added to the delegate methods. Doing so in ```numberOfSections(in:)``` would suffice.

```swift
    override func numberOfSections(in tableView: UITableView) -> Int {
        // this guard protects against crashes
        guard fetchedResultsController != nil else {
            return 0
        }
        if let sections = fetchedResultsController.sections {
            return sections.count
        }
        return 0
    }
```


## Other