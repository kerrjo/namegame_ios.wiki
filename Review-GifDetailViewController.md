## GifDetailViewController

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

