# Cord Document

## Summary

**Storage**: Photo 정보를 가지고 요청한 데이터를 ViewController 에게 전달 합니다.

**Model**: 필요한 정보 리스트

**Networking**: Downloader 를 통해 다운로드 하며 APICenter 를 통해 요청 값을 만듭니다. 그 결과를 APIProvider 가 클로저를 통해 제공

**Coordinator**: ViewController 의 화면간 이동에 대한 처리를 합니다.

## Storage

> Photo 정보를 가지고 요청한 데이터를 ViewController 에게 전달 합니다.

### Storage.swift

> PhotoStorage, SearchPhotoStorage 의 공통부분을 가지고 있습니다.

```swift
var photos: [PhotoModel] // photoModel 을 저장하는 배열입니다.
var currentPage: Int     // photos 를 불러온 마지막 page 입니다.
var isFetching: Bool     // 중복 fetch 를 막기위한 Flag 변수 입니다.
var lastIndex: Int       // photos.count - 1 을 반환 합니다.
var nextPage: Int        // currentPage + 1 을 반환 합니다.
var count: Int           // photos.count
  
func sholudDownloadNextPage(index: Int) -> Bool // download 진행 해야하는지?
func store(_ photos: [PhotoModel])              // photos 를 저장합니다.
func removeAll()                                // 초기화 합니다.
func photos(at index: Int) -> PhotoModel?       // index 를 받아 해당 photo 를 반환 합니다
```

### PhotoStorage.swift, SearchPhotoStorage.swift

```swift
// PhotoStorage.swift
// APIProvider 를 이용하여 데이터를 받아오며 delegate 를 통하여 네트워크 통신이 끝났음을 알립니다.
func fetchPhotos() 

// SearchPhotoStorage.swift
// APIProvider 를 이용하여 요청한 query 데이터를 받아오며 delegate 를 통하여 네트워크 통신이 끝났음을 알립니다.
func fetchSearchPhotos(with query: String?) 
func isNew(_ query: String) -> Bool // 새로운 query 요청인지 기존 요청인지에 대한 메서드 입니다.
```

## Model

### PhotoResponse.swift

> 네트워크 요청에 대한 Response Model 입니다.

### PhotoModel

> Response 를 ViewController 에서 필요한 정보로 변환한 Model 입니다.

## Networking

### Downloader.swift

> URLSession 을 통해 데이터를 다운로드 하는 Class 입니다.

```swift
// request 를 받아 Networking 을 진행하여 Result<Data, Error> 를 completion 으로 전달 합니다.
func downloadData(from request: URLRequest, completion: @escaping (DownloadedDataResult) -> ())
```

### APICenter.swift

> 각 요청에 맞는 request 를 반환 하는 Struct 입니다.

```swift
// 요청에 따른 request 반환
func getPhotosRequest(page: Int, per_page: Int = Constant.perPageCount) -> URLRequest?
func getSearchPhotosRequest(for query: String, page: Int, per_page: Int = Constant.perPageCount) -> URLRequest?
```

### APIProvider.swift

> Downloader, APICenter 를 통한 통신 결과를 제공하는 Class 입니다.

```swift
// 데이터를 fetch 합니다.
func fetchPhotos(_ page: Int, completion: @escaping (FetchResult<[PhotoModel]>) -> Void)
func fetchSearchPhotos(for text: String, page: Int, completion: @escaping (FetchResult<[PhotoModel]>) -> Void)

// 내부적으로 fetch 를 제네릭 함수로 만들어 중복을 줄였습니다.
func fetch<T: Codable>(_ request: URLRequest, completion: @escaping (FetchResult<T>) -> Void)
// photoModels 에 
func downloadImages(for photoModels: [PhotoModel], completion: @escaping ([PhotoModel]) -> Void)
```

### APIKey.swift

> API 요청에 필요한 key 값을 채워 넣어야 합니다.

### HTTPStatus.swift

> HTTPStatus 값을 enum 으로 가지고 있습니다.

- 현재 Int 값으로 단순히 가지고 있는데 차후 각 response 값에 따른 다른 반환이 필요해 보입니다.

## Extension

### UIViewController+Extension.swift

```swift
static var className: String // viewController 의 이름을 반환합니다.
class func instantiatingFromNib(_ name: String? = nil, bundle: Bundle? = nil) -> Self?
func instantiatingFromNib<T: UIViewController>(_ nibName: String, type: T.Type, bundle: Bundle?) -> T?
```

### UIImage+Extension.swift

```swift
var cropRatio: CGFloat
// image 를 UIGraphicsImageRenderer 를 활용해 reRendering 하여 메모리 사용량을 줄여줍니다.
func resizedImage(targetSize: CGSize) -> UIImage?
```

## Service

### AppDelegate.swift

```swift
// Coordinator pattern 을 활용하여 root controller 를 정해줍니다. (현재 TabBarController)
var coordinator: AppCoordinator?
```

## Scene

### ErrorAlertController.swift

> make factory 메서드를 활용하여 alertController 를 반환합니다.

### Cell

> configure 함수를 통해 파라미터로 받은 정보를 가지고 cell 을 configure 합니다.

### SearchView.swift

> 검색을 할 수 있는 custom View 입니다.

```swift
// Degate 를 통하여 view 의 event 를 알립니다.
func searchButtonDidTapped(text: String?)
func textFieldDidChange(text: String?)
```

### SearchRecentView.swift

> 검색 기록을 보여주는 custom View 입니다.

```swift
// Block property 를 통해 event를 처리합니다.
var recentCellAction: ((_ text: String) -> Void)?
```

## Coordinator

> ViewController 의 화면 이동에 대한 작업을 Coordinator 가 맡아 진행합니다.

화면이 많아질수록 navigationController 를 관리하기가 힘들어 지는데 이를 직관적으로 관리할 수 있게 해줍니다.

ViewController 가 화면 전환에 대한 작업을 하지않기 때문에 메시브한 ViewController 를 예방 할 수 있습니다.

### AppCoordinator.swift

> App 이 시작할 때 나오는 화면을 정하는 root coordinator 입니다.

### MainTabBarCoordinator.swift

> TabBarController 를 사용하기 위한 Coordinator

### PhotosCoordinator, PhotoSearchCoordinator

```swift
// photoDetailViewController 의 생성과 삭제를 관리합니다.
func createPhotoDetailViewController(storage: SearchPhotoStorage, currentIndex: Int)
func removePhotoDetailViewController(storage: Storage, currentIndex: Int)
```

## ViewController

> 기본적으로 Delegate 를 통해 Storage 에서 처리한 정보를 가지고 View Update 를 진행합니다.

### PhotosViewController.swift

> photo list 를 보여 줍니다.

```swift
// Delegate 를 통해 작업을 처리합니다.
func didFinishFetchPhotos(error: Error?)
func detailViewControllerDidDisappear(storage: Storage, index: Int)
```

### PhotosSearchViewController.swift

> Searched photo list 를 보여 줍니다.

### PhotoDetailViewController.swift

> 각 상위 Controller 로 부터 Storage, NavigationController 를 받아와 화면을 구성합니다.

```swift
// PhotoDetailViewController 에 필요한 정보를 set 합니다.
func setPhotos(_ storage: Storage, now currentIndex: Int)
```