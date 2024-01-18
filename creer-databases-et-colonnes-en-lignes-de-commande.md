1. ### aller dans le conteneur php et ensuite aller dans le terminal de ce dernier :
```bash
docker exec -it invoiceninja-
```

> **`! attention !`** seulement s'il est nécessaire de créer une datatable pour ensuite l'associer à une permission  : 
>```bash
>$datatable = App\Models\Datatable::create([  
>    'name' => 'Facture Proforma en cours',     
>    'permission' => 'view_datatable_quycfbgkg',
>    'data_source' => 'invoices',
>]);
>```
> à modifier en conséquence

2. ### créer une nouvelle colonne
```bash
$column = App\Models\DatatableColumn::create([
    'name' => 'id',
]);
```

3. ### attacher la colonne à la datatable : 
```bash
$datatable->column()->attach($column)
```

> ### en cas de resultat null, c'est normal !
> trouver les éléments visés via cette commande : ```bash $datatable = App\Models\Datatable::find(2); ``` 
> ne pas oublier de changer le 2 avec l'`ID` de l'objet recherché
> la colonne est normalement ajoutée

