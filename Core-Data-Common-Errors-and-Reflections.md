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

### ```getData```

    func getData(search: String = "cookies") {
        APIRequestManager.manager.getData(endPoint: "http://www.recipepuppy.com/api/?q=\(search)")  { (data: Data?) in
            if let validData = data {
                if let jsonData = try? JSONSerialization.jsonObject(with: validData, options:[]) {
                    if let wholeDict = jsonData as? [String:Any],
                        let records = wholeDict["results"] as? [[String:Any]] {
                        
                        let appDelegate = UIApplication.shared.delegate as! AppDelegate
                        let pc = appDelegate.persistentContainer
                        pc.performBackgroundTask { (context: NSManagedObjectContext) in
                            context.mergePolicy = NSMergeByPropertyObjectTrumpMergePolicy
                            
                            // Comment #2
                            // insert your core data objects here
                            for record in records {
                                // you could do this
                                let recordData = NSEntityDescription.insertNewObject(forEntityName: "Recipe", into: context) as? Recipe
                                // or this
                                let recordData = Recipe(context: context)
                                recordData?.populate(from: record)
                            }
                            do {
                                try context.save()
                            }
                            catch let error {
                                print(error)
                            }
                            
                            DispatchQueue.main.async {
                                self.initializeFetchedResultsController()
                                self.tableView.reloadData()
                            }
                        }
                    }
                }
            }
        }
    }

## Other

### Spelling

I know this sounds really nit-picky. Misspelling is an honest mistake but it bears stating that on a codebase that will live over time it is certainly worth fixing spelling errors once discovered.