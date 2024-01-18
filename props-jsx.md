## Intro :
en React, les "props" (propriétés en français) sont utilisées pour passer des données d'un composant parent à un composant enfant.

Voici comment cela fonctionne en React :

1. **Composant Parent (Parent Component) :**
	-  Un composant qui contient d'autres composants.
	-  Il peut passer des données à ses composants enfants en utilisant des props.
```bash
// Exemple de composant parent
import React from 'react';
import EnfantComponent from './EnfantComponent';

const ParentComponent = () => {
  const dataFromParent = "Données du parent";

  return (
    <div>
      <EnfantComponent propFromParent={dataFromParent} />
    </div>
  );
};

export default ParentComponent;
```
**Composant Enfant (Child Component) :**

-   Un composant qui reçoit des données de son composant parent via les props.
```bash
// Exemple de composant enfant
import React from 'react';

const EnfantComponent = (props) => {
  return (
    <div>
      <p>{props.propFromParent}</p>
    </div>
  );
};

export default EnfantComponent;
```

Dans cet exemple, `ParentComponent` a une variable `dataFromParent` qu'elle passe à `EnfantComponent` en utilisant une prop appelée `propFromParent`. Dans `EnfantComponent`, la valeur de `propFromParent` est affichée dans un paragraphe.

En résumé, les props sont utilisées pour transférer des données d'un composant à un autre, facilitant ainsi la communication entre les différents éléments de votre application React. Cela contribue à rendre les composants plus modulaires, réutilisables et facilement compréhensibles.