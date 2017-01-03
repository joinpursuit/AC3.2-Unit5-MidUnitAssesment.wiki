## Crashing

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

There were a few types of errors with the insertion of data into Core Data.

* Need to loop over JSON dictionaries.
* Need to insert on the ```context``` object passed to the block in ```performBackgroundTask```.
* Need to create the new managed object inside the loop. This is how objects are instantiated.
* **Should** only save after the loop (not in it). This is an optimization.

```swift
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
              
              // it was important to loop here
              for record in records {
                // you could do this
                let recipe = NSEntityDescription.insertNewObject(forEntityName: "Recipe", into: context) as? Recipe
                // or this
                //let recipe = Recipe(context: context)
                recipe.populate(from: record)
              }
              // but also better to save in batch, outside the loop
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
```

### Uniquing

The model file needed the title Attribute of the Entity to be non-optional and used in a constraint. Here's 2k words:

_Make the attribute non-optional_
![Attribute](https://github.com/C4Q/AC3.2-Unit5-MidUnitAssesment/blob/master/core_data_unique_1.png)


_Add a constraint to the Entity, naming the field you wish to be unique_
![Entity](https://github.com/C4Q/AC3.2-Unit5-MidUnitAssesment/blob/master/core_data_unique_2.png)

## The Filter

```swift
func initializeFetchedResultsController(filter: String? = nil) {
  let request: NSFetchRequest<Recipe> = Recipe.fetchRequest()
  let sort = NSSortDescriptor(key: "title", ascending: true)
  request.sortDescriptors = [sort]

  if let filter = filter {
    let predicate: NSPredicate = NSPredicate(format: "ingredients CONTAINS[c] %@", filter)
    request.predicate = predicate
  }

  fetchedResultsController = NSFetchedResultsController(fetchRequest: request, managedObjectContext: mainContext, sectionNameKeyPath: nil, cacheName: nil)
  fetchedResultsController.delegate = self
  
  do {
    try fetchedResultsController.performFetch()
  } catch {
    fatalError("Failed to initialize FetchedResultsController: \(error)")
  }
}
```

* The instructions were to search on "ingredients", not the title, but I didn't take off for that. 
* Some forgot the [c] that makes the search case insensitive. In combination with the automatic capitalization of the entry this caused empty results.

### Miscellanea
 
#### Spelling

I know this sounds really nit-picky. Misspelling is an honest mistake but it bears stating that on a codebase that will live over time it is certainly worth fixing spelling errors once discovered.

#### Strategy

There were some reports of those who spent an unbalanced amount of time on the two halves of the assessment. Some points were left on the table by not getting to one part or another. I think this strategy carries through to other applications in the field, from interviews to work allotted to a timeframe, either a whole project or a sprint. It's good to get a sense of the scale of the work and then dive into it.
