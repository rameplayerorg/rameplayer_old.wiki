Welcome to the rameplayer wiki!

The foremost purpose of this wiki is to define the interactions between different services and GUI.

Services:
omx_server
lcd_server
media_indexer (reads the metadata  
downloader (downloader manager for online media)

I'll be updating the wiki with sequence diagrams like one below asap.
![](http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQXV0aGVudGljYXRpb24gU2VxdWVuY2UKCmd1aS0-b214X3NlcnZlcjogcGxheQpub3RlIHJpZ2h0IG9mIGd1aTogTm90ZSB0ZXh0CgAkCi0-ABYFUGxheSBSZXNwb25zZQ&s=roundgreen)

http://www.websequencediagrams.com/cgi-bin/cdraw?lz=dGl0bGUgQXV0aGVudGljYXRpb24gU2VxdWVuY2UKCmd1aS0-b214X3NlcnZlcjogcGxheQpub3RlIHJpZ2h0IG9mIGd1aTogTm90ZSB0ZXh0CgAkCi0-ABYFUGxheSBSZXNwb25zZQ&s=roundgreen

{{sequence}}
{{{{{{ blue-modern
    alice->bob: Test
    bob->alice: Test response
}}}}}}
{{/sequence}}

@startuml
Alice -> Bob: Authentication Request
Bob --> Alice: Authentication Response

Alice -> Bob: Another authentication Request
Alice <-- Bob: another authentication Response
@enduml