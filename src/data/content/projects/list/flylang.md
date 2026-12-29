---
id: b488bea1-0fdf-47a0-8e11-7699e597134c
overview:
  cover: /content/projects/flylang/scoped_returns.jpeg
  slug: flylang
  name: Flylang
  description: "Mon propre langage de programmation : un code, plusieurs cibles."
  date: 2023-02-26
  category: f8045d2d-44de-44a4-9b64-30342192d780
  tags:
    - rust
    - typescript
    - interpreteur
    - compilateur
presentation:
  title: Flylang
  subtitle: >-
    Conception d'un langage de programmation minimaliste, expressif et
    modulaire.
related_projects:
  - c4419443-013a-46c4-9da5-844255a14be8
---
Depuis que je code, j'ai toujours voulu créer mon propre langage. Flylang, c'est ce projet : un langage haut niveau, avec ses types, ses fonctions, ses classes et sa propre façon de gérer le flux d'un programme.

Le premier interpréteur était écrit en NodeJS. Pas le choix le plus orthodoxe, mais un choix assumé : il m'a permis d'avoir vite un langage qui tourne. Aujourd'hui, je le réécris en Rust, et j'en ai profité pour repenser la syntaxe. C'est cette **v2** que je présente ici.

> **Où en est la v2 ?** La syntaxe est conçue, mais la réécriture en Rust ne l'exécute pas encore. Le détail est dans [l'avancement](#avancement).

## L'idée : un code, plusieurs cibles

À terme, un programme Flylang doit pouvoir être compilé vers plusieurs langages grâce à des add-ons, les *backends*. Un exemple d'usage : écrire un algorithme une seule fois, puis comparer ses performances en JavaScript, en Python et en Rust.

![](/content/projects/flylang/compiler.jpeg)

Une règle encadre tout ça : **un backend peut refuser un programme, mais jamais en changer le résultat.**

## Aperçu de la syntaxe

Flylang se veut minimaliste tout en restant expressif. L'essentiel tient en quelques règles :

- `nom: valeur` crée une variable, `nom:: valeur` une constante. Comme `:` sert à assigner, un simple `=` suffit pour comparer.
- Le type est optionnel et s'écrit devant : `I32 age: 25;`.
- Fonctions, conditions et boucles s'écrivent toutes `mot(arguments, corps)` : le dernier élément est toujours le corps.
- `||` commente une fin de ligne, `| ... |` un bloc.

```fly
use ("std");

I32 fn fib(I32 n,
  if(n <= 1,
    ret n;
  )
  ret fib(n - 1) + fib(n - 2);
)

|| Point d'entrée du programme
fn(*args,
  std.out.push("fib(10) = &(fib(10))");
)
```

### Tout peut renvoyer une valeur

Une condition, une boucle ou un `try` peuvent produire un résultat. Ici, la boucle renvoie le premier nombre supérieur à 50 :

```fly
Opt(I32) found: foreach(nums, item,
  if(item > 50,
    brk item;
  )
);
```

`Opt(I32)` indique que le résultat peut être vide. Un `I32` seul ne vaut jamais `nil` : l'oublier est une erreur de compilation, pas un plantage en production.

### Sortir du bon endroit

On peut nommer une fonction, une boucle ou une condition avec `@`, puis en sortir directement, même depuis un bloc imbriqué :

```fly
while @outer(running,
  foreach(tasks, task,
    if(task.failed,
      brk @outer;   || Quitte le while, pas seulement le foreach
    )
  )
)
```

### Gérer les erreurs

`try` réutilise le `else` des conditions, et peut lui aussi renvoyer une valeur :

```fly
I32 port: try(
  pass parse(txt);
)
else(ParseError e,
  pass 8080;
);
```

Si aucun `else` ne correspond à l'erreur, elle remonte à l'appelant.

### Des classes sans mots-clés de visibilité

La visibilité se lit dans la forme du nom : `nom` est public, `[nom]` protégé, `(nom)` privé, et un `.` devant le rend statique.

```fly
cs Animal(
  [name]: "Inconnu";

  fn(Str name,
    my.name: name;
  )

  fn speak(
    std.out.push("&(name) fait un bruit.");
  )
)

cs Dog(Animal,
  fn speak(
    my(Animal).speak();
    std.out.push("&(name) aboie !");
  )
)
```

L'héritage multiple est prévu, tout comme les traits et les génériques : n'importe quelle classe peut définir son propre comportement pour `+`, `=` ou une conversion de type.

### S'adapter à la cible

C'est la partie de la v2 que je préfère. Un bloc `$tag(...)` n'est compilé que si la cible correspond, et on peut même y glisser du code natif :

```fly
$linux&x86_64(
  SYS_CLOSE:: 3;
)
$linux&arm64(
  SYS_CLOSE:: 57;
)

$js&bun"console.log('Compilé pour Bun')"
$python"print('Compilé pour Python')"
```

Même principe pour les bibliothèques : `use "http"` charge la version portable, `use "target:http"` celle de la cible. Si elle n'existe pas, la compilation échoue avec une erreur claire, sans solution de repli cachée.

## Avancement

Le projet n'est **pas à l'arrêt**. La réécriture en Rust a commencé avec l'ancienne syntaxe : il reste donc à la terminer et à la faire passer à la v2.

| Étape | État |
| :------------------- | :----------------------------------------------------------------------------------- |
| Conception de la v2 | Bien avancée, quelques règles restent à trancher |
| Lexer | Quasiment terminé pour l'ancienne syntaxe, à adapter à la v2 |
| Parser | Bien avancé pour l'ancienne syntaxe ; il manque la visibilité des membres de classe |
| Analyseur | Commencé |
| Optimiseur | Pas encore commencé |
| Backends | Pas encore commencés |

Prochain objectif : exécuter l'exemple de Fibonacci ci-dessus de bout en bout.

### Outils de la réécriture

| Outil | Rôle |
| :----- | :-------------------------------------------------- |
| Rust | Lexer, parser et analyseur |
| clap | Interface en ligne de commande |
| regex | Analyse lexicale |
| toml | Lecture du fichier de configuration `flylang.toml` |

## La version originale

La première version, en Node.js et TypeScript, est aujourd'hui figée. Son lexer et son parser reposaient sur des expressions régulières. Elle proposait déjà des modules natifs (`maths`, `process`, `random`…) et un mode console interactif.

## Code source

- [Réécriture en Rust (en cours)](https://github.com/johan-jnn/flylang)
- [Version originale en NodeJS (figée)](https://github.com/Flymeth/flylang-src)