[regarder sur cette page : ](https://spatie.be/docs/laravel-permission/v6/introduction)

**commande importante pour creer un utilisateur :**
```bash
App\Models\User::create([
    'name' => 'Nom de l\'utilisateur',
    'email' => 'email@exemple.com',
    'password' => bcrypt('motdepasse'),
]);
```