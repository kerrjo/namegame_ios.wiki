Code Review Giphy

[WebService](https://github.com/kerrjo/namegame_ios/wiki/Review-WebService.swift)

[DataService](https://github.com/kerrjo/namegame_ios/wiki/Review-DataService.swift)

[Gif](https://github.com/kerrjo/namegame_ios/wiki/Review-Gif.swift)


Overall, the app is partitioned and files are separated well.

Throughout, I would suggest using more triple slash comments on declarations. These go a long way for developers accessing those items.

Here are some other Items whereby I have not yet created another page for the review

**GifDetailViewController**

Line 42 inline the function `setTrendingingLabel`

Change this

    func setupView() {
        self.activityIndicatorView.hidesWhenStopped = true
        let rightBarButtonView = UIBarButtonItem(customView: self.activityIndicatorView)
        self.navigationItem.rightBarButtonItem = rightBarButtonView
        self.activityIndicatorView.startAnimating()
        
        self.animatedImageView.animatedImage = self.gif.animatedImage
        setTrendingingLabel()
    }
    
    func setTrendingingLabel() {
        guard let trendDate = gif.trendDate else {
            self.trendingLabel.text = ""
            return
        }
        
        let dateStringPartOne = DateFormatterCache.trendedOnDateFormatter.string(from: trendDate)
        self.trendingLabel.text = "Trended on: \(dateStringPartOne)"
    }

Change to this

    func setupView() {
        self.activityIndicatorView.hidesWhenStopped = true
        let rightBarButtonView = UIBarButtonItem(customView: self.activityIndicatorView)
        self.navigationItem.rightBarButtonItem = rightBarButtonView
        self.activityIndicatorView.startAnimating()
        
        self.animatedImageView.animatedImage = self.gif.animatedImage

        guard let trendDate = gif.trendDate else {
            self.trendingLabel.text = ""
            return
        }
        
        let dateStringPartOne = DateFormatterCache.trendedOnDateFormatter.string(from: trendDate)
        self.trendingLabel.text = "Trended on: \(dateStringPartOne)"
    }



