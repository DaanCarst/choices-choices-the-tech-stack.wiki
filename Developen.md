# Develop fase

## opzetten Gatsby en Hygraph

Mijn project ben ik begonnen met het instaleren van gatsby en die te connecten met hygraph, ik heb hygraph namelijk gekozen aangezien ik die nog nooit had gelinked met een project omdat in het groepje van vervoerregio iemand anders die taak opzich had genomen. Een gatsby project heb ik aangemaakt door de volgende code in mijn command line te doen `npm install -g gatsby-cli` door dit te doen word gatsby geinstalleerd op mijn desktop, vervolgens heb ik mijn pagina gelinked met de hygraph met deze code, Hier geef ik de key van Hygraph (de key staat in de .env dus is hij hier niet zichtbaar).

```js
const IndexPage = ({ data }) => {
  const websites = data.website.websites;
```

```js
/**
 
@type {import('gatsby').GatsbyConfig}*/
module.exports = {
  siteMetadata: {
    title: Vervoerregio,
    siteUrl: https://www.yourdomain.tld,
  },
  plugins: [
    {
      resolve: "gatsby-source-graphql",
      options: {
        typeName: "WebSite", // Corrected type name
        fieldName: "website",
        url: "https://eu-central-1-shared-euc1-02.cdn.hygraph.com/content/clbe0zp4u2fkz01uj486xdza4/master",
        headers: {
          Authorization: Bearer Key // Corrected key
        },
      },
    },
  ],
};
```

## Import van images

Op mijn pagina import ik mijn images, dit doe ik met de volgende code.

```js
import logo from "../images/vervoerregio_amsterdam_logo.svg";
import dark from "../images/dark_mode_icon.svg";
import info from "../images/information_icon.svg";
```

In de HTML hieronder benoem ik in de SRC de naam die ik heb gegeven in de import om de image te laten zien op mijn website.

```HTML
<img src={logo} alt="logo vervoerregio" />
```

## Data ophalen met GraphQL

Gatsby werkt erg goed samen met Graphql, wat goed van past komt omdat ik dit kan gebruiken om data op te kunnen halen uit Hygraph. Hiervoor moet ik eerst een query uit hygraph exporteren, hiervoor heb ik de volgende query gebruikt. In deze query haal ik de homepage van een partner op (de link naar hun home pagina), de slug, id & de Titel (naam van de partner).

```js
export const query = graphql`
  query MyQuery {
    website {
      websites {
        id
        titel
        slug
        homepage
      }
    }
  }
`;
```

Vervolgens toon ik deze data met de volgende HTML code. Hier maak ik een soort for each loop dat er voor zorcht dat ik voor elke partner die er is hygraph staat de titel en de link naar de homepage toon.

```HTML
<ul class="partners-container">
          {websites.map((website, index) => (
            <a class="partners">
              <li key={index}>{website.titel}</li>
              <li key={index}>{website.homepage}</li>
            </a>
          ))}
        </ul>
```

## Nieuwe pagina aanmaken in Gatsby

Het is erg makkelijk om in een Gatsby een nieuwe pagina aan te kunnen maken, het enige wat ik namelijk moet doen is een nieuw .js bestand aan maken en die noemen naar de nieuwe pagina die ik nodig heb, in dit geval was dat de [info pagina](https://github.com/DaanCarst/choices-choices-the-tech-stack/blob/main/src/pages/info.js).




