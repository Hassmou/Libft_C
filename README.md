*This project has been created as part of the 42 curriculum by hrhalmi.*

# 📚 Libft

![Language](https://img.shields.io/badge/Language-C-blue?style=for-the-badge&logo=c)
![School](https://img.shields.io/badge/42-Curriculum-black?style=for-the-badge)
![Library](https://img.shields.io/badge/Static_Library-libft.a-success?style=for-the-badge)

## 📖 Description

**Libft** est le tout premier projet du cursus 42. En programmation C, l'accès aux fonctions standards facilite grandement le développement. L'objectif de ce projet est de recoder une sélection de fonctions fondamentales de la bibliothèque standard C (`libc`), ainsi que des fonctions utilitaires supplémentaires et des outils de manipulation de listes chaînées.

Ce projet permet de comprendre en profondeur le fonctionnement bas niveau de la gestion mémoire, des pointeurs et des chaînes de caractères, tout en constituant une bibliothèque statique personnelle (`libft.a`) réutilisable dans l'ensemble des futurs projets C de la formation.

---

## 🧩 Description détaillée de la bibliothèque

La bibliothèque est divisée en trois parties principales :

### 1. Fonctions de la `libc` (Part 1)
Réimplémentation à l'identique des fonctions standards du C (préfixées par `ft_`), sans dépendance externe (à l'exception de `malloc` pour `calloc` et `strdup`) :
* **Vérification et manipulation de caractères :** `ft_isalpha`, `ft_isdigit`, `ft_isalnum`, `ft_isascii`, `ft_isprint`, `ft_toupper`, `ft_tolower`.
* **Manipulation de chaînes de caractères :** `ft_strlen`, `ft_strlcpy`, `ft_strlcat`, `ft_strchr`, `ft_strrchr`, `ft_strncmp`, `ft_strnstr`, `ft_strdup`.
* **Manipulation de la mémoire :** `ft_memset`, `ft_bzero`, `ft_memcpy`, `ft_memmove`, `ft_memchr`, `ft_memcmp`, `ft_calloc`.
* **Conversion :** `ft_atoi`.

### 2. Fonctions supplémentaires (Part 2)
Fonctions utilitaires absentes de la `libc` ou adaptées pour faciliter le traitement de chaînes et l'écriture sur des descripteurs de fichiers :
* **Gestion avancée des chaînes :** `ft_substr` (extraction de sous-chaîne), `ft_strjoin` (concaténation avec allocation), `ft_strtrim` (suppression de caractères en début et fin), `ft_split` (découpage en tableau de chaînes selon un délimiteur), `ft_itoa` (conversion d'un entier en chaîne).
* **Itération fonctionnelle :** `ft_strmapi` (application d'une fonction avec création d'une nouvelle chaîne), `ft_striteri` (application d'une fonction directement par adresse).
* **Écriture sur File Descriptor (`fd`) :** `ft_putchar_fd`, `ft_putstr_fd`, `ft_putendl_fd`, `ft_putnbr_fd`.

### 3. Manipulation de listes chaînées (Part 3)
Implémentation d'une structure générique `t_list` (contenant un pointeur `void *content` et un pointeur `struct s_list *next`) accompagnée de ses fonctions de gestion :
* **Création et ajout :** `ft_lstnew`, `ft_lstadd_front`, `ft_lstadd_back`.
* **Consultation :** `ft_lstsize`, `ft_lstlast`.
* **Suppression et libération mémoire :** `ft_lstdelone`, `ft_lstclear`.
* **Parcours et transformation :** `ft_lstiter`, `ft_lstmap`.

```mermaid
flowchart LR
    Head(["t_list *lst"]) --> Node1["Node 1<br/>content | next"]
    Node1 --> Node2["Node 2<br/>content | next"]
    Node2 --> Node3["Node 3<br/>content | next"]
    Node3 --> Null(["NULL"])
```

---

## 🛠️ Instructions

### 1. Compilation
Le projet est compilé avec `cc` et les flags `-Wall -Wextra -Werror`, puis archivé via `ar` pour produire `libft.a` à la racine du dépôt.

* **Compiler la bibliothèque :**
  ```bash
  make
  ```
* **Nettoyer les fichiers objets (`.o`) :**
  ```bash
  make clean
  ```
* **Nettoyer les fichiers objets et l'archive `libft.a` :**
  ```bash
  make fclean
  ```
* **Recompiler entièrement le projet :**
  ```bash
  make re
  ```

### 2. Utilisation dans un projet C
Pour utiliser `libft.a` dans vos propres programmes, incluez le header `libft.h` dans vos fichiers sources et liez l'archive lors de la compilation :

```c
#include "libft.h"

int main(void)
{
    ft_putendl_fd("Hello from Libft!", 1);
    return (0);
}
```

```bash
cc -Wall -Wextra -Werror main.c libft.a -o mon_programme
```

---

## 📚 Resources

### 📖 Documentation & Références
* **Pages de manuel Linux (`man`) :** `man 3 string`, `man 3 stdlib`, `man 3 malloc`, `man 3 write`.
* **Différences glibc / BSD libc :** Étude du comportement de fonctions comme `strlcpy`, `strlcat` et `calloc` selon les systèmes.
* **La Norme 42 :** Règles de formatage et contraintes strictes du code C à 42.

### 🤖 Utilisation de l'IA
* **Compréhension des concepts :** Clarification du fonctionnement de certaines fonctions standards (notamment les chevauchements mémoire dans `memmove` et les cas limites de `calloc`).
* **Débogage et cas limites (*edge cases*) :** Identification des scénarios particuliers à tester (pointeurs `NULL`, tailles nulles, débordements d'entiers `INT_MIN`/`INT_MAX` dans `ft_itoa` et `ft_atoi`, gestion des fuites mémoire dans `ft_split` et `ft_lstmap`).