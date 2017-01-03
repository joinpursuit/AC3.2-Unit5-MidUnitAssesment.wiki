## Errors

```swift
    override func numberOfSections(in tableView: UITableView) -> Int {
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