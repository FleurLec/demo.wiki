
**Exemple d'appel : **

la table d entrée est INPUT, elle contient les variablesZ_var1 et Z_var2. la cible est txresil.

```SAS
data INPUT;
Z_var1=1;Z_var2=3;txresil=1;nmcli=1;output;
Z_var1=10;Z_var2=3;txresil=1;nmcli=2;output;
Z_var1=10;Z_var2=4;txresil=1;nmcli=3;output;
Z_var1=1;Z_var2=3;txresil=1;nmcli=4;output;
Z_var1=1;Z_var2=3;txresil=1;nmcli=5;output;
Z_var1=10;Z_var2=4;txresil=1;nmcli=6;output;

Z_var1=10;Z_var2=10;txresil=0;nmcli=7;output;
Z_var1=1;Z_var2=10;txresil=0;nmcli=8;output;
Z_var1=1;Z_var2=10;txresil=0;nmcli=9;output;
Z_var1=10;Z_var2=4;txresil=0;nmcli=10;output;
run;


%freqcorel(INPUT, txresil,,, NMCLI NMCNT);
%freqcorel(INPUT, txresil, 2, Z_var1 Z_var2,);
```
