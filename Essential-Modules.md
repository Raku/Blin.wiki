These modules are considered essential<sup>\*</sup> and should be part of a more frequent Blin run to identify any potential issues. Additionally they **must** pass tests - having no *new* failure is not sufficient, as it is for the main Blin run.

This module list is now used when you run `bin/blin.p6 --essential` on the `coke/cleanup` branch

| Name | From  | Reason | Notes |
|------|-------|--------|-------|
| _ | jubilatious |
| Ake  | coke  | RELENG |
| App::MoarVM::Debug | patrickb |
| App::Prove6 | patrickb |
| App::Prove6 | rstar |
| App::Rak | patrickb |
| App::Zef-Deps | rstar | eco    |
| Badger | patrickb |
| Base64 | patrickb |
| Base64::Native | patrickb |
| BSON::Simple | patrickb |
| Config::TOML | rstar |
| cro  | coke  |        |
| DateTime::Format | rstar |
| DateTime::Parse | rstar |
| DateTime::Timezones | patrickb |
| DB::Pg | jdv |
| DB::SQLite | patrickb |
| DBDish::ODBC | patrickb |
| DBIish | rstar |
| Digest | rstar |
| Digest::MD5 | rstar |
| Email::MIME | patrickb |
| Encode | rstar |
| fez | patrickb |
| File::Directory::Tree | rstar |
| File::Find | rstar |
| File::HomeDir | patrickb |
| File::Temp | patrickb |
| File::Temp | rstar |
| File::Which | rstar |
| Getopt::Long | patrickb |
| Getopt::Long | rstar |
| Grammar::Debugger | patrickb |
| Grammar::Debugger | rstar |
| Grammar::Profiler::Simple | rstar |
| HTTP::Easy | rstar |
| HTTP::Status | rstar |
| HTTP::UserAgent | rstar |
| Humming-Bird | patrickb |
| IO::Capture::Simple | rstar |
| IO::Socket::Async::SSL | jdv |
| IO::Socket::SSL | jdv |
| IO::Socket::SSL | rstar |
| IO::String | rstar |
| JSON::Class | rstar | | Which one? Both?
| JSON::Fast | rstar |
| JSON::Tiny | rstar |
| L10N | rstar |
| LibraryCheck | rstar |
| LibraryMake | rstar |
| LibXML | rstar |
| License::SPDX | rstar |
| Linenoise | jubilatious |
| Log::Async | patrickb |
| Log::Timeline | patrickb |
| LWP::Simple | rstar |
| META6 | rstar |
| MIME::Base64 | rstar |
| MoarVM::Remote | patrickb |
| NativeHelpers::Blob | rstar |
| NativeLibs | rstar |
| Net::SMTP | patrickb |
| Net::SMTP::Client::Async | patrickb |
| OO::Monitors | rstar |
| OpenSSL | rstar |
| Path::Finder | rstar |
| PathTools | rstar |
| PDF  | jdv   | canary |
| Pod::To::HTML | rstar |
| Pod::Usage | rstar |
| PrettyDump | jubilatious |
| PSGI | rstar |
| Rainbow | patrickb |
| Readline | rstar |
| Red  | coke  |        | Currently blocked by #39
| Shell::Command | rstar |
| sigpipe | rstar |
| Spreadsheet::XLSX | patrickb |
| SSL | jdv |
| TAP | rstar |
| Temp::Path | rstar |
| Template6 | rstar |
| Terminal::ANSIColor | rstar |
| Terminal::ANSIParser | rstar |
| Terminal::LineEditor | rstar |
| Terminal::Print | patrickb |
| Terminal::Widgets | patrickb |
| Test::META | rstar |
| Test::Mock | patrickb |
| Test::Mock | rstar |
| Test::Output | rstar |
| Test::When | rstar |
| Text::CSV | jubilatious |
| URI | rstar |
| XML | jubilatious |
| YAMLish | rstar |
| zef  | rstar | eco    |


<sup>\*</sup> This is a manually curated list with input from several folks on \#raku and Rakudo Star. Do you have a module to add? Please add a row here - this will eventually go into a Blin config file and you can submit a PR.
