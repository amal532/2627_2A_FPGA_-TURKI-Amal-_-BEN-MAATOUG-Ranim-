# TP1 – FPGA – Tutoriel Quartus

**Auteurs :** Ranim ben maatoug et Amal Turki

## Introduction

Ce TP a pour but de découvrir Quartus Prime et de tester des composants VHDL sur une carte FPGA DE10-Nano (puce 5CSEBA6U23I7). Nous avons réalisé trois composants :

- un bouton qui commande une LED ;
- une LED qui clignote, grâce à une bascule et à un compteur qui ralentit l'horloge de 50 MHz, avec un reset actif à l'état bas ;
- un chenillard sur 10 LED.

Nous avons aussi comparé nos schémas avec ceux du RTL Viewer.

## Objectifs

- Parcourir toute la chaîne : VHDL → simulation → synthèse → placement/routage → bitstream → test sur carte.
- Passer du combinatoire au séquentiel.
- Concevoir un système complet (encodeurs, contrôleur HDMI, mémoire).

## 1. Prise en main de Quartus

Nous avons d'abord alimenté la carte par le port USB, puis créé le projet. Il doit porter le même nom que l'entity.

### 1.1 Premier composant VHDL

#### Code source

```vhdl
library ieee;
use ieee.std_logic_1164.all;

entity tuto_fpga is
    port (
        pushl : in std_logic;
        led0 : out std_logic
    );
end entity tuto_fpga;

architecture rtl of tuto_fpga is
begin
    led0 <= pushl;
end architecture rtl;
```

> **Il faut lancer la synthèse avant le Pin Planner : c'est elle qui donne à Quartus les noms des ports de l'entity.**

| Signal | Broche   | Direction |
|:------:|:------:|:---------:|
| `led0` | `PIN_AG28` | sortie |
| `pushl` | `PIN_AH27` | entrée |

#### Photo Pin Planner

<p align="center">
  <img width="1590" height="1005" alt="8a173fa0-1447-46c0-b60e-0fecee3582fc" src="https://github.com/user-attachments/assets/658c8b7a-1d25-4a4d-83a8-c5754729e800" />
</p>

### 1.2 Compilation et programmation de la carte

**Compile Design** enchaîne quatre étapes :

1. analyse et synthèse ;
2. fitter (placement et routage) ;
3. assembleur (génération du `.sof`) ;
4. analyse de timing.

### 1.3 Comportement inversé

La LED est allumée par défaut et s'éteint quand on appuie sur l'encodeur. Pour inverser ce comportement, on ajoute `not` dans l'architecture :

```vhdl
architecture rtl of tuto_fpga is
begin
    led0 <= not pushl;
end architecture rtl;
```

## 2. Faire clignoter une LED

### Question 1

<p align="center">
  <img width="997" height="201" alt="c7006007-44c3-489d-9917-5a096b374d31" src="https://github.com/user-attachments/assets/08d2a4ec-3336-4aac-b1a5-b700bef787af" />
</p>

### Code source pour faire clignoter la LED

```vhdl
library ieee;
use ieee.std_logic_1164.all;

entity led_blink is
    port (
        i_clk : in std_logic;
        i_rst_n : in std_logic;
        o_led : out std_logic
    );
end entity led_blink;

architecture rtl of led_blink is
    signal r_led : std_logic := '0';
begin
    process(i_clk, i_rst_n)
    begin
        if (i_rst_n = '0') then
            r_led <= '0';
        elsif (rising_edge(i_clk)) then
            r_led <= not r_led;
        end if;
    end process;
    o_led <= r_led;
end architecture rtl;
```

### Explication du code

Ce code inverse l'état de la LED à chaque front montant de l'horloge.

- **Entrées et sortie :** l'horloge `i_clk`, le reset `i_rst_n` (actif à l'état bas) et la sortie `o_led`.
- **Mémoire :** le signal `r_led` garde l'état de la LED.
- **Reset :** dès que `i_rst_n` vaut `'0'`, `r_led` passe à `'0'` sans attendre l'horloge (reset asynchrone).

En matériel, c'est une bascule D dont l'entrée reçoit sa propre sortie inversée. Avec une horloge à 50 MHz, la LED clignote à 25 MHz : c'est trop rapide pour l'œil, il faut donc ajouter un compteur.

### Schéma correspondant à ce code VHDL

<p align="center">
  <img width="902" height="435" alt="2588293b-b87f-453b-99eb-c168dc71535e" src="https://github.com/user-attachments/assets/fb1691fa-f159-4090-96f9-3fa059c37842" />
</p>

### Le schéma proposé par RTL Viewer

<p align="center">
  <img width="1007" height="777" alt="c718cb8e-0a49-4acb-81a3-181bd312e82f" src="https://github.com/user-attachments/assets/fd0835d5-2461-4058-bb0c-c32ed7a67549" />
</p>

### Comparaison entre les deux schémas

Les deux schémas correspondent : un registre `r_led` cadencé par `i_clk`, avec un reset asynchrone actif à l'état bas (`i_rst_n` sur `CLRN`). La sortie Q revient sur l'entrée D après inversion et commande aussi `o_led`.

Quartus présente seulement deux différences : l'inverseur est dessiné comme un rond sur l'entrée D, et une entrée de reset synchrone `SCLR` apparaît, non utilisée (forcée à 0).

`r_led` change à chaque front montant, donc la fréquence de la LED est celle de l'horloge divisée par 2.

### Modification de process

Après l'ajout du process qui divise la fréquence, le code ne fonctionnait pas, pour deux raisons :

- `r_led_enable` était utilisé sans être déclaré, ce qui causait des erreurs de compilation ;
- aucun process n'écrivait dans `r_led`, qui restait à `'0'` : la LED restait éteinte même si le compteur tournait.

Nous avons donc corrigé le code.

### Nouveau code

```vhdl
library ieee;
use ieee.std_logic_1164.all;

entity led_blink is
    port (
        i_clk   : in  std_logic;
        i_rst_n : in  std_logic;
        o_led   : out std_logic
    );
end entity led_blink;

architecture rtl of led_blink is
    signal r_led        : std_logic := '0';
    signal r_led_enable : std_logic := '0';
begin
    -- Diviseur de fréquence : une impulsion toutes les ~100 ms
    process(i_clk, i_rst_n)
        variable counter : natural range 0 to 5000000 := 0;
    begin
        if (i_rst_n = '0') then
            counter := 0;
            r_led_enable <= '0';
        elsif (rising_edge(i_clk)) then
            if (counter = 5000000) then
                counter := 0;
                r_led_enable <= '1';
            else
                counter := counter + 1;
                r_led_enable <= '0';
            end if;
        end if;
    end process;

    -- Bascule de la LED sur autorisation
    process(i_clk, i_rst_n)
    begin
        if (i_rst_n = '0') then
            r_led <= '0';
        elsif (rising_edge(i_clk)) then
            if (r_led_enable = '1') then
                r_led <= not r_led;
            end if;
        end if;
    end process;

    o_led <= r_led;
end architecture rtl;
```

### Explication du code

Ce code fait clignoter la LED à environ 5 Hz avec deux process qui utilisent la même horloge de 50 MHz.

- **Premier process (diviseur de fréquence) :** `counter` compte jusqu'à 5 000 000, puis repart à zéro. À ce moment, `r_led_enable` vaut `'1'` pendant un seul cycle (20 ns). On obtient une impulsion toutes les 100 ms environ.
- **Second process (LED) :** `r_led` s'inverse à chaque impulsion. La LED change donc d'état toutes les 100 ms, soit une période d'environ 200 ms.
- **Reset :** `i_rst_n` remet à zéro le compteur, l'enable et la LED.

Nous utilisons un signal d'autorisation (enable) plutôt qu'une horloge dérivée. Tout le design reste ainsi synchrone sur une seule horloge, ce qui évite les problèmes de skew et simplifie l'analyse de timing.

La valeur 5 000 000 fixe la vitesse de clignotement. On pourrait la rendre configurable avec un generic.

### Schéma proposé correspondant au nouveau code

<p align="center">
  <img width="923" height="550" alt="ab5dbc3e-f8bc-45f0-8798-25e0a16d9661" src="https://github.com/user-attachments/assets/03e7d00a-f3e3-4e3c-82c1-c5934976d212" />
</p>

### Schéma généré par RTL Viewer

<p align="center">
  <img width="1816" height="1136" alt="93ac9317-18dc-4d96-aae9-7916a778831c" src="https://github.com/user-attachments/assets/4653f94a-0cc0-4d83-b1f4-168e2d49e5ca" />
</p>

### Comparaison entre les deux schémas

Les deux schémas correspondent. On retrouve le compteur de 23 bits, le comparateur avec 5 000 000 (`4C4B40` en hexadécimal), les registres `r_led_enable` et `r_led`, et la sortie `o_led`.

Seule la représentation change :

- **Compteur :** Quartus utilise un additionneur (+1) et un multiplexeur, qui remet le compteur à 0 quand il atteint 5 000 000.
- **LED :** `r_led_enable` est relié à l'entrée `ENA` du registre `r_led`, et l'inversion se fait sur l'entrée D.
- **Reset :** les entrées `SCLR` (reset synchrone) sont bloquées à 0. Le reset utilisé est `CLRN`, relié à `i_rst_n`, asynchrone et actif à l'état bas.

Le circuit est donc conforme au code VHDL.

### Question 11 : que veut dire `_n` ?

`_n` signifie « actif à l'état bas » : le reset se déclenche quand le signal vaut `'0'`, d'où le test `if (i_rst_n = '0') then`.

Le bouton `KEY0` vaut `'1'` au repos et `'0'` quand on appuie. Appuyer déclenche donc le reset, et le circuit fonctionne normalement le reste du temps.

## Chenillard

### Code

```vhdl
library ieee;
use ieee.std_logic_1164.all;

entity chenillard is
    port (
        i_clk   : in  std_logic;
        i_rst_n : in  std_logic;
        o_led   : out std_logic_vector(9 downto 0)
    );
end entity chenillard;

architecture rtl of chenillard is
    signal r_led        : std_logic_vector(9 downto 0) := "0000000001";
    signal r_led_enable : std_logic := '0';
begin
    -- Diviseur de fréquence : une impulsion toutes les ~100 ms
    process(i_clk, i_rst_n)
        variable counter : natural range 0 to 5000000 := 0;
    begin
        if (i_rst_n = '0') then
            counter := 0;
            r_led_enable <= '0';
        elsif (rising_edge(i_clk)) then
            if (counter = 5000000) then
                counter := 0;
                r_led_enable <= '1';
            else
                counter := counter + 1;
                r_led_enable <= '0';
            end if;
        end if;
    end process;

    -- Décalage circulaire de la LED allumée sur autorisation
    process(i_clk, i_rst_n)
    begin
        if (i_rst_n = '0') then
            r_led <= "0000000001";
        elsif (rising_edge(i_clk)) then
            if (r_led_enable = '1') then
                r_led <= r_led(8 downto 0) & r_led(9);
            end if;
        end if;
    end process;

    o_led <= r_led;
end architecture rtl;
```

### Explication du code

Ce code décrit un chenillard de 10 LED : une seule LED est allumée et elle se déplace en boucle.

- **État des LED :** `r_led` contient 10 bits et vaut `"0000000001"` au départ.
- **Premier process (diviseur de fréquence) :** comme pour le clignotement, il met `r_led_enable` à `'1'` pendant un cycle toutes les 100 ms environ.
- **Second process (décalage) :** à chaque impulsion, `r_led(8 downto 0) & r_led(9)` décale les bits d'un cran vers la gauche. Le bit sorti par le haut revient en bas.
- **Reset :** il remet le compteur à 0 et rallume la LED 0.

Tout le design reste synchrone sur l'horloge de 50 MHz. On règle la vitesse en changeant la valeur 5 000 000.

### Vidéo Démonstrative

https://github.com/user-attachments/assets/39c9006a-f1c8-4eef-8e78-5c240f43b60d

### RTL Viewer

<p align="center">
  <img width="1823" height="1126" alt="4e9a9ae6-ea2e-45b6-bd9d-a671ea8a8995" src="https://github.com/user-attachments/assets/08cb9e3f-05b2-45d6-a0b8-5f4c719fca61" />
</p>

## Conclusion

Ce TP nous a permis de suivre toutes les étapes de conception sur FPGA : écriture du VHDL, synthèse, assignation des broches, compilation et programmation de la carte.

Nous en retenons que :

- le VHDL décrit du matériel (registres, compteurs, comparateurs), pas un programme ;
- le RTL Viewer permet de vérifier que le circuit correspond à ce qui était prévu ;
- un compteur est nécessaire pour ralentir l'horloge et voir la LED clignoter ;
- chaque registre doit avoir un reset.

Enfin, le chenillard nous a permis de réutiliser ces notions dans un composant conçu par nous-mêmes.
