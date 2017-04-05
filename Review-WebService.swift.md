## WebService.swift

It is good that there is repeated use of a single sessionManager

Also, the delegate declaration looks good:

`weak var networkErrorDelegate: NetworkErrorDelegate?`

### Suggestions
Here are some suggestions for modification

***

Declares internal class UrlComponents in WebService
Use iOS URLComponents and URLQueryItems. Using URLQueryItems already does urlEncoding of items

I.e.

     let baseUrlString = "https://api.giphy.com/v1/gifs”
     let apiKey = "dc6zaTOxFJmzC"

     var urlComponents = URLComponents(string: baseUrlString)
     urlComponents?.queryItems = [
            URLQueryItem(name: "api_key", value: self.apiKey),
            URLQueryItem(name: "offset", value: "\(self.offset)"),
            URLQueryItem(name: "limit", value: "\(self.limit)"),
        ]
        
    if let targetURL = urlComponents?.url?.appendingPathComponent(self.path) {

Note: this will create a url with proper notation ? & and =  and will be urlencoded

***

In the method fetchTrendingGifs()

It does check for Error != nil and calls delegate with error, but does not return error when data is nil, and does not check status code

One suggestion is to guard the logic

    { (data, response, error) -> Void in

      guard let data = data, let error == nil 
      else {
        self.networkErrorDelegate?.errorOccured
      } 
      var status = 0`
      if let httpResponse = response as? HTTPURLResponse {
        status = httpResponse.statusCode
      }

      if 200...299 ~= status {

      }

***

Also, concerning error handling, the protocol NetworkErrorDelegate has two possible error methods

    protocol NetworkErrorDelegate: class {
      func errorOccured(_ description: String)
      func errorSerializingResponse()
    }

Perhaps, having one method that returns error information would be be better. Create an enum with all of the possible errors and the relevant info for those errors

    enum NetworkError {
      case errorInResponse(NSError)
      case parsingError(String)
      case invalidStatusCode(Int)
      case missingData
    }

Modify the protocol to have one method and pass the error on

    protocol NetworkErrorDelegate: class {
      func errorOccured(_ networkError: NetworkError)
    }

So the logic would then report the appropriate error

    guard let data = data, let error == nil 
    else {
      if let error = error {
        self.networkErrorDelegate?.errorOccured(.errorInResponse(error as NSError))
      } else {
        self.networkErrorDelegate?.errorOccured(.missingData)
      }
    } 

    var status = 0
    if let httpResponse = response as? HTTPURLResponse {
      status = httpResponse.statusCode
    }

    if 200...299 ~= status {
      do {
        try JSONSerialization

      } catch {
        self.networkErrorDelegate?.errorOccured(.parsingError(error.localizedDescription))
      }
    } else {
      self.networkErrorDelegate?.errorOccured(.invalidStatusCode(status))	
    }


The current do statement at line 60 contains a lot of logic just to catch the single try on JSONSerialization

The proposed changes will guard early for pertinent data and error, check the status and then do try

***

Also for testing purposes, move the completionHandler logic into its own method.  This way, an automated testCase can offer mockObjects for data, response and error and test the results

    func fetchTrendingGifs(_ amount: Int, offset: Int, completion: @escaping ([AnyObject]) -> Void) {
        let dataTask = self.sessionManager.dataTask(with: request, completionHandler: { (data, response, error) -> Void in
            processResponse(data, response, error, completion)

***

Line 62, 76 Remove `() -> Void in`

Change This
    
    DispatchQueue.main.async { () -> Void in
      self.networkErrorDelegate?.errorSerializingResponse()
    }


To This

    DispatchQueue.main.async { 
      self.networkErrorDelegate?.errorSerializingResponse()
    }


***

Line:59
Use trailing closure

Change this
    
    let dataTask = self.sessionManager.dataTask(with: request, completionHandler: { (data, response, error) -> Void in

    })
        
To This

    let dataTask = self.sessionManager.dataTask(with: request) { (data, response, error) -> Void in

    }
