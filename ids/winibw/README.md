# WinIBW (Windows Bibliotheksystem)

WinIBW is a Windows-based client application used by libraries to access and work with the German Union Catalogue (ZDB) and other library cataloguing systems. It can be customized and extended with scripts that automate cataloguing tasks, simplify workflows and provide additional functionality.

## W3ID for WinIBW

The .htaccess file defines HTTP redirects from persistent, human-readable URLs provided by w3id.org to the actual locations of WinIBW scripts and resources hosted by the Berlin State Library (sbb) and Gemeinsamer Bibliotheksvverbund (kxp) .

These redirects provide stable, persistent URLs independent of the underlying server infrastructure. If repositories are moved or their hosting locations change, only the redirect rules need to be updated. Existing WinIBW configurations and references remain valid.

## Examples

| Category | W3ID | Target URL |
|---|---|---|
| SBB – ZDB Scripts | https://w3id.org/winibw/sbb/zdb/ | https://winibw-repo.sbb.berlin/winibw/zdb/ |
| SBB – ZDB Script Configuration | https://w3id.org/winibw/sbb/zdb/default_prefs/defaultScriptButtons.txt | https://winibw-repo.sbb.berlin/winibw/zdb/default_prefs/defaultScriptButtons.txt |
| KXP – KXP Scripts | https://w3id.org/winibw/kxp/scripts/allFiles.zip | https://winibw.gbv.de/update_v4/scripts/allFiles.zip |

## Contact
Maintainer: [cKlee](https://github.com/cKlee).
