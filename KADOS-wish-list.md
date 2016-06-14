KADOS supports the basic features of the Daisy Online Delivery protocol, version 1 and 2.0.2. This is a wish list on features we'd like to implement (not in a prioritized order, but some features might depend on another feature). Suggestions are of course very welcome, throw us a mail at info@kolibre.org or to our publicly available development mailing list dev@kolibre.org.

DODP v1:
* Support for receiving user announcements
* Support for storing and fetching user bookmarks
* Support for protected digital talking books (PDTB) via getKeyExhangeObject operation
* Support for dynamic menus via getQuestions operation
* Support for browsing user content (requires implementation of getQuestions)
* Support for acqusition service model (requires implementation of getQuestions)

DODP v2:
* Support for DAISY Online Delivery Protocol 2.0.2 optional operations
o	5.2.1. The getServiceAnnouncements Operation
o	5.2.2. The markAnnouncementsAsRead Operation
o	5.2.3. The updateBookmarks Operation
o	5.2.4. The getBookmarks Operation
o	5.2.5. The addContentToBookshelf Operation
o	5.2.6. The getQuestions Operation
o	5.2.7. The getUserCredentials Operation
o	5.2.8. The getKeyExchangeObject Operation
o	5.2.9. The getTermsOfService Operation
o	5.2.10. The acceptTermsOfService Operation
o	5.2.11. The setProgressState Operation
