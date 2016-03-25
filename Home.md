# IPRdownloader

Slouží pro automatické stahování ze serveru IPR.  
Program při spuštění vypíše seznam titulů dostupných dat z IPR  
` $ iprdownloader.py` 
 
Pro hledání dle přibližného _názvu_ slouží `--alike `  
program najde záznamy jejichž název obsahuje vloženou frázi  
ale již nevypíše seznaznam _názvů_ ale přímo `http://..` adresy na odpovídající soubor(y).

dále jsou volitelné  
souřadnicový systém `--crs ` je na výběr S-JTSK (5514) nebo WGS 84 (4326) jsou možné i ESPG kody (předdefinován S-JTSK)  
formát souborů `--format ` definuje formát souboru (na výběr shp, dxf, ..) (předdefinován shp)  
výstupní soubor `--outdir `  je předdefinován na /data/

při pridání `--d ` program soubory stáhne do předdefinované složky `/data/`  
a následně zazipované soubory rozbalí do složky se stejným jménem jako archiv  
př.: `/HM_Ekola_den_p_shp.zip`  rozbalí do `/HM_Ekola_den_p_shp/...`
