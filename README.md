## Rapport Etudiant

### Touhami

Problèmes rencontrés :

> Le HTML et le CSS offrent tellement de possibiltés que parfois pour faire une chose, il existe differentes manieres de le faire. C'est là que se trouve la plus grande diffculté.

=> reflechir bien avant sur papier et ne pas hesiter à se renseigner dans la docs si il existe une balise ou un attributs plus adaptée à notre cas de figure. (s'inspirer des sites rencontrés, en inspectant le code)

>Tout ce qui concernen les dimensions et les unités utilisées.

=> Tester, et aussi regarder dans la docs HTML/CSS à quoi correspondent les unités.

>L'utilisation des sélécteurs.

=> Apprendre à affiner la selection, afin d'avoir un site homogéne et à la fois doté d'une personnalisation accru.

>la mise en place de la partie responsive.

=> Question du responsive à prendre dés le début.

=> Pour tous les points revoir les supports de cours.

Positif :

> les sites mis en avant, qui sont issus de nos recherches. Offrent des alternatives et des solutions pertinentes à la problématique de se déplacer de maniere ecologique.(avoir un velo, le réparer etc...)


### Bastien

Problèmes rencontrés:

> (Dans le formulaire) text-overflow: ""; retourne une erreur lors de la vérification du code CSS sur https://jigsaw.w3.org/css-validator/validator. Cependant nous l'avons délibérement laissé car nous pensons que cela ne pose pas de réel problème technique, et nous n'avons pas trouvé d'alternatives qui coupait le nom des jours de cette manière. 
text-overflow: clip; ne marchait pas car le nom des jours était coupé à la bordure de la case de la table, et changer le margin ou padding ne donnait pas de résultat concluant.

> (Dans le formulaire) L'erreur WAVE 'Empty form label' issue des labels contenant chaque checkbox est inévitable car rajouter un caractère ramènerait à casser la structure de la table en mettant le caractère dans chaque case (le but étant d'avoir seulement la checkbox présente). Comme au-dessus, cette erreur n'a pas d'incidence technique et fonctionnel sur le formulaire, et le problème d'accessiblité qui lui est lié ne présente pas une réelle pertinence (vu que c'est une simple checkbox qui n'a pas un but informatique).

Améliorations possibles:

> (Dans le formulaire) La création de checkbox personnalisées pour remplacer celles de base utilisées dans la table des horaires permettrait la checkbox de couvrir toute la case de son heure/jour correspondante.



![Build Status](https://gitlab.com/pages/plain-html/badges/master/build.svg)

---

Example plain HTML site using GitLab Pages.

Learn more about GitLab Pages at https://pages.gitlab.io and the official
documentation https://docs.gitlab.com/ce/user/project/pages/.

---

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](https://github.com/thlorenz/doctoc)*

- [GitLab CI](#gitlab-ci)
- [GitLab User or Group Pages](#gitlab-user-or-group-pages)
- [Did you fork this project?](#did-you-fork-this-project)
- [Troubleshooting](#troubleshooting)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## GitLab CI

This project's static Pages are built by [GitLab CI][ci], following the steps
defined in [`.gitlab-ci.yml`](.gitlab-ci.yml):

```
image: alpine:latest

pages:
  stage: deploy
  script:
  - echo 'Nothing to do...'
  artifacts:
    paths:
    - public
  only:
  - master
```

The above example expects to put all your HTML files in the `public/` directory.

## GitLab User or Group Pages

To use this project as your user/group website, you will need one additional
step: just rename your project to `namespace.gitlab.io`, where `namespace` is
your `username` or `groupname`. This can be done by navigating to your
project's **Settings**.

Read more about [user/group Pages][userpages] and [project Pages][projpages].

## Did you fork this project?

If you forked this project for your own use, please go to your project's
**Settings** and remove the forking relationship, which won't be necessary
unless you want to contribute back to the upstream project.

## Troubleshooting

1. CSS is missing! That means that you have wrongly set up the CSS URL in your
   HTML files. Have a look at the [index.html] for an example.

[ci]: https://about.gitlab.com/gitlab-ci/
[index.html]: https://gitlab.com/pages/plain-html/blob/master/public/index.html
[userpages]: https://docs.gitlab.com/ce/user/project/pages/introduction.html#user-or-group-pages
[projpages]: https://docs.gitlab.com/ce/user/project/pages/introduction.html#project-pages
