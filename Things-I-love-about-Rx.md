# Things I love about Rx
(where I put awesome things about Rx-life)

***

Johan Cruyff said:
> Soccer is simple, but it is difficult to play simple.

I agree 100% with him, but need a little modification, so:
> __ is simple, but it is difficult to __ simple.

Because We can replace __ with so much options. Likes: "Design"/ "Cooking - cook" / "Singing - Sing"/ "Design"  even "Love" 👯‍♂️, ...
So everyday, I say to myself: "CODING is simple, but it is difficult to CODE simple." >> Keep's coding simple.

***

## Rx-programming makes me be a better dev
Hope so

## Rx-programming is fun
Playing with RxSwift make me exciting whole boring day.
**Observable** is cool guy, abstract and reliable.
His cousins (**Driver**, **Single**, **Subject**, ...) were useful at some specified nights.
Mr. **UIKit** equiping Rx-sword can eliminate BUGs in one G-string.
...

Early day, I think RxSwift is quite complex but day by day, it becomes more friendly.

## Rx + MVVM = 80% (maybe more)
In my opinion, we can use MVVM architecture combining with Rx for **80% applications** on around the world **AND NOT WORRY SO MUCH ABOUT IT**. I usually hear people say: "MVC is good", "Viper is good", "Ribs is awesome", ... 

But for me, "MVVM is just enough". Not so hard to learn, but make me comfortable. I can _seperate_ my projects to beautiful, reusable and quite simple components. At the same time, Rx help me _binding data_ easily. (So, say goodbye to KVO, KVC - scary things 😨 ). With good friends, everyone can be better 👍 

### My code is cleaner
Yesterday, i decided to refactor our side project from MVC to MVVM, and using RxSwift. 

Our application has a screen for loading and showing tracks, podcasts and playlists from my iPhone.
- It call MediaLibraryManager for data.
- It save above to Core Data.
- It query Core Data for finalize displaying.
- It can filter tracks by name.
...

> One year ago, my VC is about 350 lines. It have to do so much stuff.

![](https://user-images.githubusercontent.com/3960588/52693094-5ccd3e80-2f98-11e9-9e7e-98891b9ceba6.png)

> Now, my VC is about 160 lines. It only display UI and call View Model for any task. My code is simple enough to understand.

![](https://user-images.githubusercontent.com/3960588/52693186-97cf7200-2f98-11e9-9f6e-22228efb48d3.png)

### My code is cleaner, again
> tableView.reloadData() gone!

One year ago, i need to care about where to put "reloadData()" - method for reload cells of a table view.
Hmm, maybe when:
- After loaded data from library.
- After filtered data with any keyword.
This method have to be called on Main Thread. What will be happen if i forgot call it? -> Please leave a comment.

> UITableView datasource & delegate gone!

It sounds nonsense! But it works!
Please let RxCocoa (or RxDataSources) help you reduce 'repeat-and-repeat' code like these.
My code becomes:
```swift
override func bindData() {
        viewModel = LibraryViewModel(libraryType: type)

        setupLoading(list: tableView, with: viewModel)

        viewModel.isEmpty
            .map { !$0 }
            .bind(to: noDataLabel.rx.isHidden)
            .disposed(by: disposeBag)

        // Bind items
        dataSource = RxTableViewSectionedReloadDataSource<SongSection>(configureCell: { (_, table, index, model) -> UITableViewCell in
            let cell = table.dequeueReusableCell(withIdentifier: R.reuseIdentifier.librarySongCell, for: index)!
            cell.config(song: model)
            return cell
        }, titleForHeaderInSection: { (ds, index) -> String? in
            ds[index].header
        }, sectionIndexTitles: { (ds) -> [String]? in
            ds.sectionModels.map { $0.header.first?.stringValue ?? "" }
        })
        viewModel.sections
            .bind(to: tableView.rx.items(dataSource: dataSource))
            .disposed(by: disposeBag)

        // Delegate
        tableView.rx.itemSelected
            .subscribe(onNext: { [weak self] index in
                self?.tableView.deselectRow(at: index, animated: false)
            })
            .disposed(by: disposeBag)

        tableView.rx.modelSelected(SongMO.self)
            .subscribe(onNext: { model in
                let item = PlayerItem(song: model)
                AppUtils.showPlayer(withItem: item)
            })
            .disposed(by: disposeBag)
    }
```

In above code, you can see:
- My sectioned table view's binding its cells with **Observable 1**.
- My empty label's binding its visible with **Observable 2**.

**Observable 1** & **Observable 2** can emit new event anytime. Mr. Table & Miss Label will update their state automatically. They **REACT** with changes of the storming world.