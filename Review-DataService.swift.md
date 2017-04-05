## DataService.swift

***

Line 48 - 58 has multiple guard statements and all return the same thing on else

Combine into one guard statement

    guard let imageDictionary = gif["images"] as? [AnyHashable: Any],
    let downsizedDictionary = imageDictionary["fixed_width_downsampled"] as? [AnyHashable: Any],
    let fullsizedDictionary = imageDictionary["original"] as? [AnyHashable: Any],

    else {
      return self.errorGif
    }
        

***

Line 60
Use isEmpty
    if downsizedUrlString != "" {
      downsizedUrl = URL(string: downsizedUrlString)!

    if !downsizedUrlString.isEmpty {
      downsizedUrl = URL(string: downsizedUrlString)!
         
 
***
     
Line 42
Force unwrap will crash when nil

    completion!(gifArray)

Use
    completion?(gifArray)


***

Line 21,22

The forced try! Is suspicious. If Data is not created from the URL will probably runtime error
FLAnimatedImage is expecting Data!

    let gifData = try! Data(contentsOf: errorGifUrl)
    let animatedGif = FLAnimatedImage(animatedGIFData: gifData)!

Use `try?` It will set gifData to nil on error

Passing nil for the Data! FLAnimatedImage may return a valid FLAnimatedImage


***

Line 74

Optional from dictionary if ‘id’ Does not exist
    gifToReturn.id = gif["id"] as? String

Perhaps

    gifToReturn.id = (gif["id”]??””) as? String

***

Line 84

Use guard instead of let and return errorGifSizeDetails in else of the guard and return GifSizeDetail if the guard succeeds.

