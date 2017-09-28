KADOS supports all required operations in the DAISY Online Delivery protocol, version 1 and 2.0.2, and some of the optional operations. Below we present wish lists on features we would like to implement (not in a prioritized order, but some features might depend on other features).

Already implemented operations and features are available to check at our Github-page with KADOS releases https://github.com/kolibre/Kolibre-KADOS/releases/

### Wish list DODP v1
Support for DAISY Online Delivery Protocol version 1 [optional operations](http://www.daisy.org/projects/daisy-online-delivery/drafts/20100402/do-spec-20100402.html#apiReferenceOptional)
* Support for dynamic menus via getQuestions operation (development in progress autumn 2017)
* Support for browsing user content (development in progress autumn 2017)
* Support for acqusition service model (development in progress autumn 2017)
* Support for protected digital talking books (PDTB) via getKeyExhangeObject operation

### Wish list DODP v2
Support for DAISY Online Delivery Protocol version 2.0.2 [optional operations](http://www.daisy.org/projects/daisy-online-delivery/2-0/DODP2-0-2.html#optional-operations)
* Support for addContentToBookshelf Operation (implemented but not released)
* Support for getUserCredentials Operation (implemented but not released)
* Support for getQuestions Operation (development in progress autumn 2017)
* Support for getKeyExchangeObject Operation

### Wish list other features
* Speech synthesis (TTS) for the production of audiotitles from texttitles (which is necessary to support reading of titles on players without integrated TTS). The open source TTS alternative [eSpeak](http://espeak.sourceforge.net/) and other with open API:s.
* Web browser admin interface for the administration of the service
* Features for adding users and books via a web browser admin interface

Suggestions are welcome, throw us a mail at info@kolibre.org or to our publicly available development mailing list dev@kolibre.org (archive available at https://groups.google.com/a/kolibre.org/forum/#!forum/dev)

### And for reference, features in DODP we already support

DODP v1 
* logOn (required)
* logOff (required)
* getServiceAttributes (required)
* setReadingSystemAttributes (required)
* getContentList (required)
* getContentMetadata (required)
* issueContent (required)
* getContentResources (required)
* returnContent (optional)
* getServiceAnnouncements (optional)
* markAnnouncementsAsRead (optional)
* setBookmarks (optional)
* getBookmarks (optional)

DODP v2
* logOn (required)
* logOff (required)
* getContentList (required)
* getContentResources (required)
* returnContent (required)
* setProgressState (optional)
* getTermsOfService (optional)
* acceptTermsOfService (optional)
* getServiceAnnouncements (optional)
* markAnnouncementsAsRead (optional)
* updateBookmarks (optional)
* getBookmarks (optional)