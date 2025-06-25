These modules are considered essential and should be part of a more frequent Blin run to identify any potential issues. Additionally they **must** pass tests - having no *new* failure is not sufficient, as it is for the main Blin run.

Name | Reason | Notes | Proposed By 
--|--|--|--
cro | | | coke
Red | | Currently blocked by #39| coke
Ake | | Needed for release management | coke

```
10:44 < jdv> i'd say all the cro dists, zef, DBIish, DB::Pg, the handful of ssl dists at least


16:41 < jdv> oh, the PDF module should probably be on this list in that case.  it typically finds more regressions than
             anything else, iirc:)
```



Curate listing from [Rakudo *](https://github.com/rakudo/star/blob/master/etc/modules.txt)


```
zef
App::Zef-Deps
L10N
File-Find
Terminal-ANSIColor
Terminal-ANSIParser
Terminal-LineEditor
Readline
Config-TOML              git  https://github.com/atweiden/config-toml.git                            0.1.3     
MIME-Base64              git  https://github.com/raku-community-modules/MIME-Base64.git              1.2.3     
YAMLish                  git  https://github.com/Leont/yamlish.git                                   0.1.2     
JSON-Fast                git  https://github.com/timo/json_fast.git                                  0.19      
File-Directory-Tree      git  https://github.com/labster/p6-file-directory-tree.git                  master    
File-Temp                git  https://github.com/2colours/raku-File-Temp.git                         0.0.11    
NativeHelpers-Blob       git  https://github.com/salortiz/NativeHelpers-Blob.git                     v0.1.12   
NativeLibs               git  https://github.com/salortiz/NativeLibs.git                             v0.0.9    
DBIish                   git  https://github.com/raku-community-modules/DBIish.git                   0.6.6     
XML                      git  https://github.com/raku-community-modules/XML.git                      0.3.6     
LibXML                   git  https://github.com/libxml-raku/LibXML-raku                             0.10.14   
Template6                git  https://github.com/raku-community-modules/Template6.git                0.14.0    
URI                      git  https://github.com/raku-community-modules/uri.git                      0.3.8     
JSON-Class               git  https://github.com/jonathanstowe/JSON-Class.git                        v0.0.21   
META6                    git  https://github.com/jonathanstowe/META6.git                             v0.0.30   
License-SPDX             git  https://github.com/jonathanstowe/License-SPDX.git                      v3.26.0   
Test-META                git  https://github.com/jonathanstowe/Test-META.git                         v0.0.20   
OO-Monitors              git  https://github.com/jnthn/oo-monitors.git                               1.1.5     
Test-Mock                git  https://github.com/jnthn/test-mock.git                                 1.8       
Grammar-Profiler-Simple  git  https://github.com/raku-community-modules/Grammar-Profiler-Simple.git  0.05      
Grammar-Debugger         git  https://github.com/jnthn/grammar-debugger.git                          1.0.2     
JSON-Tiny                git  https://github.com/moritz/json.git                                     v1.0      
PathTools
OpenSSL
IO-Socket-SSL
LWP-Simple 
Digest-MD5 
HTTP-Status
PSGI
HTTP-Easy                git  https://github.com/raku-community-modules/HTTP-Easy.git                1.2       
Test-When                git  https://github.com/raku-community-modules/perl6-Test-When.git          2.0       
Digest                   git  https://github.com/grondilu/libdigest-raku.git                         1.1.0     
Temp-Path                git  https://github.com/ufobat/perl6-Temp-Path.git                          1.001008  
Test-Output              git  https://github.com/raku-community-modules/perl6-Test-Output.git        1.001006  
DateTime-Parse           git  https://github.com/sergot/datetime-parse.git                           0.9.3     
Encode                   git  https://github.com/sergot/perl6-encode.git                             0.0.4     
HTTP-UserAgent           git  https://github.com/sergot/http-useragent.git                           1.2.0     
Pod-To-HTML              git  https://github.com/raku/Pod-To-HTML.git                                v0.8.1    
File-Which               git  https://github.com/azawawi/raku-file-which.git                         1.0.4     
Shell-Command            git  https://github.com/raku-community-modules/Shell-Command.git            1.1       
LibraryMake              git  https://github.com/retupmoca/P6-LibraryMake.git                        v1.0.5    
IO-String                git  https://github.com/hoelzro/p6-io-string.git                            master    
DateTime-Format          git  https://github.com/supernovus/perl6-datetime-format.git                0.1.5     
IO-Capture-Simple        git  https://github.com/JJ/raku-io-capture-simple.git                       v0.0.2    
Getopt-Long              git  https://github.com/Leont/getopt-long6.git                              0.4.2     
TAP                      git  https://github.com/Raku/tap-harness6.git                               0.3.15    
Path-Finder              git  https://github.com/Leont/path-finder.git                               0.4.7     
Pod-Usage                git  https://github.com/Leont/pod-usage.git                                 v0.0.1    
sigpipe                  git  https://github.com/Leont/sigpipe.git                                   0.0.3     
App-Prove6               git  https://github.com/Leont/app-prove6.git                                0.0.18    
LibraryCheck             git  https://github.com/jonathanstowe/LibraryCheck.git                      v0.0.12   
```

```
15:12 < patrickb> Cro, DBIish, DB::Pg, DB::SQLite, DBDish::ODBC, Humming-Bird, Ake, App::MoarVM::Debug, App::Prove6,
                  App::Rak, Badger, Base64, Base64::Native, BSON::Simple, DateTime::Timezones, Email::MIME, Email, fez,
                  zef, File::HomeDir, File::Temp, Getopt::Long, Grammar::Debugger, Log::Async, Log::Timeline,
                  MoarVM::Remote, Net::SMTP,  Net::SMTP::Client::Async, OO::Monitors, Rainbow, Spreadsheet::XLSX,
                  Terminal::
15:12 < patrickb> LineEditor, Terminal::Print, Terminal::Widgets, Test::Mock
23:16 < disbot3> <jubilatious1_98524> @Coke Linenoise
23:17 < disbot3> <jubilatious1_98524> @Coke Text::CSV
23:18 < disbot3> <jubilatious1_98524> @Coke XML
23:25 < disbot3> <jubilatious1_98524> @Coke PrettyDump
23:39 < disbot3> <jubilatious1_98524> @Coke _ (lowbar)
```