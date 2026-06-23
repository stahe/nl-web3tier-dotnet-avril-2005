# Een webapplicatie met drie lagen bouwen met Spring.NET en VB.NET

➡️ Bijbehorende cursus:  
[Een webapplicatie met drie lagen bouwen met Spring.NET en VB.NET](https://stahe.github.io/nl-web3tier-dotnet-avril-2005/)

---

## Inleiding

In dit document wordt uitgelegd hoe u een **webapplicatie met een drielaagse architectuur** kunt ontwikkelen met behulp van **VB.NET**, **ASP.NET** en **Spring.NET**.  

Het doel is om te laten zien hoe je een applicatie kunt structureren door een duidelijke scheiding aan te brengen tussen:

- de gebruikersinterface  
- de bedrijfslogica  
- de toegang tot gegevens  

Het **Spring.NET**-framework wordt gebruikt om de componenten van de applicatie te configureren en samen te stellen volgens het **IoC (Inversion of Control)**-principe.

Deze aanpak maakt het met name mogelijk om de implementatie van een laag te wijzigen zonder dat dit invloed heeft op de andere delen van de applicatie. 

---

## Doelstellingen van de tutorial

De belangrijkste doelstellingen van dit document zijn:

- het schrijven van een **webapplicatie met 3 lagen**:
  - gebruikersinterface
  - bedrijfslaag
  - gegevenslaag
- de applicatie configureren met **Spring IoC**
- **verschillende versies van de applicatie** produceren door de implementatie van een of meer lagen te wijzigen, om zo de flexibiliteit van de architectuur te illustreren.  
 
---

## Gebruikte tools

De tutorial maakt gebruik van de volgende tools:

- **Visual Studio .NET** — ontwikkelomgeving
- **Cassini** — webserver voor het uitvoeren van de applicatie
- **NUnit** — framework voor unit-tests
- **Spring.NET** — configuratie en integratie van de verschillende lagen van de webapplicatie 

---

## Niveau van het document

Dit document is bedoeld voor een **gemiddeld tot gevorderd** publiek. Om het te kunnen begrijpen, moet men al bekend zijn met verschillende concepten op het gebied van .NET- en webontwikkeling. 

---

## Aanbevolen vereisten

Om deze tutorial optimaal te kunnen volgen, is het aan te raden om kennis te hebben van:

- de **taal VB.NET**
- **webontwikkeling met ASP.NET**
- het principe **IoC (Inversion of Control)**
- de basisprincipes van het **Spring.NET**-framework 

---

## Aanbevolen documenten

De volgende documenten kunnen nuttig zijn om de vereiste kennis op te doen:

- *Inleiding tot de taal VB.NET aan de hand van voorbeelden*
- *Webontwikkeling met ASP.NET 1.1*
- *Spring IoC voor .NET*
- Officiële documentatie van **Spring.NET** 

---

## Achtergrond en pedagogische aanpak

Deze tutorial is geïnspireerd op een vergelijkbaar document uit het Java-ecosysteem:

**Drielaagse architecturen en MVC-architecturen met Struts, Spring en Java**

Het doel is om aan te tonen dat:

- de **Java (J2EE)**- en **.NET**-architecturen op zeer vergelijkbare principes zijn gebaseerd
- de vaardigheden die in de ene omgeving zijn opgedaan, **in de andere kunnen worden hergebruikt**.  
 
--- 
 
## Gepresenteerde architectuur 
 
De ontwikkelde applicatie volgt een **drielaagse MVC-architectuur**:
