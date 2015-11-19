[CLGeocoder and CLPlacemark Tutorial – How to Find Location Information](http://www.devfright.com/clgeocoder-and-clplacemark-tutorial-how-to-find-location-information/)

You have to make some minor changes to get this working:

* Info.plist - add new row with key NSLocationWhenInUseUsageDescription , with type String, and value some text

* ViewController.m  - in method (void)viewDidLoad add [self.locationManager requestWhenInUseAuthorization];

* ViewController.m - add  #import '<'AddressBookUI/AddressBookUI.h'>'

Nice to have

* more space for the address data - select the UILabel in your storyboard, open the Attributes inspector and set Lines to more than 1, for example 10.

* when you type in an address, you want to see it on the label - in the method searchBox, under CLPlacemark *placemark, add self.myAddress.text = [NSString stringWithFormat:@"%@", ABCreateStringWithAddressDictionary(placemark.addressDictionary, YES)];


