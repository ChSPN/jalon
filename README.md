<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/bandeau-fixe.svg" />
  <img width="100%" alt="Jalon : garder le fil de ses candidatures" src="docs/images/bandeau.svg" />
</picture>

Qui faut-il relancer, et quand ? Que disait l'annonce ? Après quelques dizaines de candidatures, un tableur ne suffit plus pour répondre.

Jalon range tout au même endroit et indique chaque jour la première chose à faire.

> Projet personnel, conçu et développé seule en décembre 2026. L'application s'utilise sur un PC et n'envoie aucune donnée. Son code n'est pas public : cette page la présente en images, avec un extrait.

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## Le parcours d'une candidature

<img width="100%" alt="Noter : l'offre, le CV envoyé, le contact. Suivre : les étapes, les relances, les rappels. Se préparer : le récap, les compétences, les questions." src="docs/images/schema.svg" />

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## L'application en images

### 1. Une relance faite, un entretien à préparer

L'accueil dit par quoi commencer. Les relances sont calculées à partir de ce qui s'est déjà passé. Le récap d'un entretien réunit le rendez-vous, le poste et les échanges passés.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="docs/images/capture-accueil.png" />
  <img width="100%" alt="Démonstration : une relance est notée depuis l'accueil, puis la liste des candidatures mène à une fiche et au récap de l'entretien." src="docs/images/demo.webp" />
</picture>

### 2. Le soir, l'écran s'assombrit

Les couleurs suivent le réglage de Windows, ou le choix de la personne.

<img width="100%" alt="La page d'accueil en couleurs de nuit" src="docs/images/nuit-haut.png" />

<sub>Les entreprises et les personnes de ces images sont inventées.</sub>

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## Trois choix, trois raisons

| Choix | Raison |
|---|---|
| **Les données restent sur le PC** | Une recherche d'emploi est personnelle. Une copie de sauvegarde est faite chaque jour, et les dix dernières sont gardées. |
| **Les règles sont séparées de l'écran et de la base** | Le calcul d'une relance se teste seul, sans ouvrir l'application. |
| **Un avertissement du compilateur bloque la construction** | Les petits défauts sont corrigés tout de suite, au lieu de s'accumuler. |

## Un extrait du code

Une entreprise annonce parfois la date de sa réponse. Dans ce cas, Jalon ne propose pas de la relancer avant le lendemain de cette date.

La règle :

```csharp
/// <summary>A company that said when it would answer is left alone until the day after.</summary>
private static DateOnly AfterExpectedAnswer(JobApplication application, DateOnly due) =>
    application.ExpectedAnswerOn is { } expected && expected >= due ? expected.AddDays(1) : due;
```

Son test, avec trois dates annoncées : avant la relance prévue au 7ᵉ jour, le jour même, et bien après.

```csharp
[TestMethod]
[DataRow(5, 7)]
[DataRow(7, 8)]
[DataRow(20, 21)]
public void FollowUp_ShouldWaitForTheAnnouncedAnswer(int announced, int expected)
{
    var application = Application(ApplicationStatus.Sent, (ApplicationEventType.Sent, 0));
    application.ExpectedAnswerOn = Sent.AddDays(announced);

    Assert.AreEqual(
        Sent.AddDays(expected),
        NextActionRules.Next(application, Sent, FollowUpPlan.Default)?.Due);
}
```

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## Technologies

| Partie | Outils |
|---|---|
| `Jalon.Domain` : les règles de gestion | C#, .NET 10 |
| `Jalon.Infrastructure` : les données | EF Core, SQLite |
| `Jalon.Web` : les écrans | Blazor |
| `tests` : près de 300 tests automatisés | MSTest |

<p><img width="100%" alt="" src="docs/images/fil.svg" /></p>

## En savoir plus

- [Mon profil GitHub](https://github.com/ChSPN)
- [Mon profil LinkedIn](https://www.linkedin.com/in/charlene-scomparin/)
