# apetito Product API Client for Flutter

The official Dart client for the apetito Product API. This package provides a convenient and type-safe way to access product data from your Flutter applications. 🍽️

## Features
- Easy to Use: A simple, intuitive interface for interacting with the API.
- Type-Safe: Work with strongly-typed Dart models for all API responses, reducing runtime errors.
- OAuth2 Handled: Seamlessly handles authentication using the standard OAuth2 package.
- Official & Supported: Maintained and endorsed by the Apetito team.


## Getting Started
Follow these two simple steps to start using the client in your project.

### 1. Register for a client
Before you can use the API, you need to register for a client to get your unique client_id and client_secret.

➡️ [Register at the apetito Developer Portal](https://developers.apetito.co.uk/)


### 2. Add to Your Project
Add the package as a dependency in your `pubspec.yaml` file:
```dart
dependencies:
  apetito_product_api_client: 
    git:
      url: https://github.com/Apetito-UK/flutter-product-api-client.git
      ref: main
```

Then, run your package manager to install it:
```dart
flutter pub get
```

### Usage Example
Here is a complete example of how to authenticate and fetch a list of products.

```dart
import 'package:apetito_product_api_client/apetito_product_api_client.dart';
import 'package:oauth2/oauth2.dart';

Future<void> main() async {
  final client = await clientCredentialsGrant(
    Uri.https('identity.apetito.co.uk', '/connect/token'),
    'client_id',
    'client_secret',
    scopes: ['Products.Read.All'],
  );

  final api = ApetitoProductApiClient(
    client: client,
  );

  for (var product in await api.productService.getProducts()) {
    print(product);
  }

  client.close();
}
```

### Explanation
1. **Authentication**: The oauth2.clientCredentialsGrant method handles the OAuth2 flow. It securely exchanges your client_id and client_secret for an access token required to make API calls.

2. **API Client Initialization**: The authenticated client (which automatically adds the auth token to headers) is passed into the ApetitoProductApiClient constructor.

3. **Fetching Data**: You can now access different services on the api object. In this case, we use api.productService to call the getProducts() method.

4. **Error Handling & Cleanup**: The try/catch block ensures that any issues during the process are caught and handled gracefully. The finally block guarantees that client.close() is called to free up network resources, even if an error occurs.

