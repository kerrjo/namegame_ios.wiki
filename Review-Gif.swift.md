In Gif.swift

The use of implicitly unwrapped optionals should be reconsidered

    var id: String!
    var bitlyUrl: URL!
    var source: URL!
    var trendDate: Date!

Implicitly unwrapped optionals are optionals and can be used where optionals are used where optionals are used

ie
        guard let trendDate = gif.trendDate else {
            self.trendingLabel.text = ""
            return
        }


The unwrapping nature of these properties allows access to the values without unwrapping explicitly. But must not be accessed if they are nil

Make them optional so they will force the user of the calls to unwrap the values

    var id: String?
    var bitlyUrl: URL?
    var source: URL?
    var trendDate: Date?
