# WinIBW (Windows Bibliotheksystem)

WinIBW is a Windows-based client application used by libraries to access and work with the German Union Catalogue (ZDB) and other library cataloguing systems. It can be customized and extended with scripts that automate cataloguing tasks, simplify workflows and provide additional functionality.

## W3ID for WinIBW

The .htaccess file defines HTTP redirects from persistent, human-readable URLs provided by w3id.org to the actual locations of WinIBW scripts and resources hosted by the Berlin State Library (Staatsbibliothek zu Berlin) and OCLC.

These redirects provide stable, persistent URLs independent of the underlying server infrastructure. If repositories are moved or their hosting locations change, only the redirect rules need to be updated. Existing WinIBW configurations and references remain valid.

## Examples

| Category | W3ID | Target URL |
|---|---|---|
| SBB – ZDB Scripts | https://w3id.org/winibw/sbb/zdb/ | https://winibw-repo.sbb.berlin/winibw/zdb/ |
| SBB – ZDB Script Configuration | https://w3id.org/winibw/sbb/zdb/default_prefs/defaultScriptButtons.txt | https://winibw-repo.sbb.berlin/winibw/zdb/default_prefs/defaultScriptButtons.txt |
| SBB – ZDB Tables | https://w3id.org/winibw/sbb/zdb/Tables/ | https://winibw-repo.sbb.berlin/winibw/zdb/Tables/ |
| SBB – ZDB Scripts Directory | https://w3id.org/winibw/sbb/zdb/Scripts/ | https://winibw-repo.sbb.berlin/winibw/zdb/Scripts/ |
| SBB – Set Scripts | https://w3id.org/winibw/sbb/set/ | https://winibw-repo.sbb.berlin/winibw/set/ |
| SBB – CSV Scripts | https://w3id.org/winibw/sbb/csv/ | https://winibw-repo.sbb.berlin/winibw/csv/ |
| SBB – Logger Scripts | https://w3id.org/winibw/sbb/logger/ | https://winibw-repo.sbb.berlin/winibw/logger/ |
| SBB – ExcelTool Scripts | https://w3id.org/winibw/sbb/excelTool/Scripts/ | https://winibw-repo.sbb.berlin/winibw/excelTool/Scripts/ |
| SBB – ExcelTool Files | https://w3id.org/winibw/sbb/excelTool/Files/ | https://winibw-repo.sbb.berlin/winibw/excelTool/Files/ |
| SBB – Notify Scripts | https://w3id.org/winibw/sbb/notify/ | https://winibw-repo.sbb.berlin/winibw/notify/ |
| SBB – O Scripts | https://w3id.org/winibw/sbb/o/ | https://winibw-repo.sbb.berlin/winibw/o/ |
| SBB – Miscellaneous Scripts | https://w3id.org/winibw/sbb/misc/ | https://winibw-repo.sbb.berlin/winibw/misc/ |
| SBB – ZDB Download Files | https://w3id.org/winibw/sbb/zdb/Files/ | http://winibw-repo.sbb.berlin/winibw/zdb/Files/ |

## Contact
Maintainer: [cKlee](https://github.com/cKlee)".
