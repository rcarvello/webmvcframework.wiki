## Internationalization & Localization

Definitions about internationalization and localizations are:  

_Internationalization_
>   1) Commerce: The growing tendency of corporations to operate across national boundaries.
>   2) Marketing and Computing: An approach to designing products and services that are easily adaptable to different cultures and languages.

_Localization_
> The practice of adjusting a product's functional properties and characteristics to accommodate the language, cultural, political and legal differences of a foreign market or country.

Like other frameworks, WebMVC provides support to write software applications aiming at reaching a larger audience by means of internationalization and localization. The definition 2) of internationalization is interpreted in WebMVC how the capability to build, with little effort, the GUI of a software in different natural languages. This capability allows the presentation of your application to people of different nations or with specific visualization requirements. 

The term localization is the counterpart of internationalization. Having a product or service that is ready for the international market, with the term localization we refer to the process that adapt a product or service to meet the needs of a language, culture or desired population’s “look-and-feel”. From one side, we can say that the internationalization focuses on the structure of your application because it builds several static contents ready to serve people of different nations or culture. On the other side, the localization process places a user within a context that is near, familiar and easy to use. It can be regarded as a dynamic aspect that restrict the wide context of a multilinguistic application to the smaller context suitable for the user. It is trivially to observe that the most important part of a localization process is the translation of a word or a text from one language to another, but localization is a bit more. For example, a message could be written in a completely different manner when we write it for a nation rather than another one, even if the message conveys the same semantics.  

These aspects are considered by WebMVC by means of a standard way to build multilanguage applications. In example 8.1, we show an MVC Unit, named Localization, that manages a GUI capable to shift language from a page written in English to a page written in Italian:

 