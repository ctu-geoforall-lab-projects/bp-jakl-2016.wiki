# IPRdownloader

Slouží pro automatické stahování ze serveru IPR.  
Program při spuštění vypíše seznam titulů dostupných dat z IPR  
` $ iprdownloader.py` 
 
Pro hledání dle přibližného _názvu_ slouží `--alike `  
program najde záznamy jejichž název obsahuje vloženou frázi a vypíše jejich seznam  

dále jsou volitelné  
* souřadnicový systém `--crs ` je na výběr S-JTSK (5514) nebo WGS 84 (4326) jsou možné i ESPG kody (předdefinován S-JTSK)  
* formát souborů `--format ` definuje formát souboru (na výběr shp, dxf, ..) (předdefinován shp)  
                       pro stahování rasterových souborů (v zip) je nutné změnit formát na jpeg nebo tiff
* výstupní soubor `--outdir `  je předdefinován na /data/

Pro stažení souborů slouží `--d `  
Program soubory stáhne do předdefinované složky `/data/` a následně zazipované soubory rozbalí do složky se stejným jménem jako archiv  
př.: `/HM_Ekola_den_p_shp.zip`  rozbalí do `/HM_Ekola_den_p_shp/...`  
   Je nutné dávat pozor, protože soubory v obou zobrazení mají stejný název.   
   Tudíž při každém dalším stažení stejného souboru ale v jiném zobrazení dojde k přepsání toho stávajícícho!   
   
nakonec stažené soubory importuje do databáze PostgreSQL (na server geo102.fsv.cvut.cz)