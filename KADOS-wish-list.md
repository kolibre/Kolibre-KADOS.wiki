KADOS supports all required operations in the DAISY Online Delivery protocol, version 1 and 2.0.2. This is a wish list on features we'd like to implement (not in a prioritized order, but some features might depend on other features). Suggestions are of course very welcome, throw us a mail at info@kolibre.org or to our publicly available development mailing list dev@kolibre.org (archive available at https://groups.google.com/a/kolibre.org/forum/#!forum/dev)

### Wish list DODP v1
Support for DAISY Online Delivery Protocol version 1 [optional operations](http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#apiReferenceOptional)
* Support for receiving user announcements
* Support for storing and fetching user bookmarks
* Support for protected digital talking books (PDTB) via getKeyExhangeObject operation
* Support for dynamic menus via getQuestions operation
* Support for browsing user content (requires implementation of getQuestions)
* Support for acqusition service model (requires implementation of getQuestions)

### Wish list DODP v2
Support for DAISY Online Delivery Protocol version 2.0.2 [optional operations](http://www.daisy.org/projects/daisy-online-delivery/2-0/DODP2-0-2.html#optional-operations)
* 5.2.1. The getServiceAnnouncements Operation
* 5.2.2. The markAnnouncementsAsRead Operation
* 5.2.3. The updateBookmarks Operation
* 5.2.4. The getBookmarks Operation
* 5.2.5. The addContentToBookshelf Operation
* 5.2.6. The getQuestions Operation
* 5.2.7. The getUserCredentials Operation
* 5.2.8. The getKeyExchangeObject Operation

Wish list other features
* Speech synthesis (TTS) for the production of audiotitles from texttitles (which is necessary to support reading of titles on players without integrated TTS). The open source TTS alternative [eSpeak](http://espeak.sourceforge.net/) and other with open API:s.
* Web browser admin interface for the administration of the service
* Features for adding users and books via the web browser admin interface

### Update 24th October 2016
DODP v2 updated with optional operations: 
* 5.2.9. The getTermsOfService Operation
* 5.2.10. The acceptTermsOfService Operation
* 5.2.11. The setProgressState Operation
Release available at https://github.com/kolibre/Kolibre-KADOS/releases/tag/kolibre-kados-v0.2.1
