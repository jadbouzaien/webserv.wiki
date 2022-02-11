### Directive
Une directive est appelée par son nom, suivi des ses paramètres, séparés par des espaces. Elle doit être terminée par le symbole _;_.

### Contexte
Les contextes sont des directives suivies de brackets `{}` qui peuvent contenir d'autres directives. On
Quand aucun contexte n'est ouvert, seul un server peut être déclaré.

### Location et Sub-locations
Une location possède forcément un uri, déclaré ainsi:
`location location_path {}`
représenté par une string, qui peut être obtenue via la fonction membre get_uri()
Pour ouvrir une location dans une location, l'uri de la location fille doit commencer par celui de la location mère:
`location /location_path{ location /location_path/sub_loc {} }`

### Directives propres au Contexte Server
- **listen**
`Listen [ip] | [port] | [ip:port]`
Peut accepter une ip, un port, ou une paire d'ip:port
Stockés sous la forme `typedef pair<string, in_port_t> listen_pair_t`
Par défaut, l'ip vaut "*" (signifiant any ip) et le port 80.
Valeur si directive absente: *:80
Plusieurs paires d'ip port peuvent être listen par un seul server.
Elles sont stockées dans un `set<listen_pair_t>`
On peut vérifier si une paire d'ip:port est "écoutée" par un serveur (savoir si une requête donnée peut lui être attribué) avec la fonction membre `bool has_listen(const listen_pair_t &listen_pair)`
Plusieurs servers peuvent écouter les mêmes ip:port, auquel cas la requêtes est attribuée comme suit:
http://nginx.org/en/docs/http/request_processing.html

- **server_name**
`Server_name [string] [...]`
Stocké dans un `set<string>`
Sert à attribuer les requêtes selon leur host (lien au dessus)
Peut 
On peut vérifier la présence d'un nom avec  `bool has_name(const std::string &name)`
Valeur si directive absente: "" (empty string)

### Directives propre au Contexte Location
**Alias**
`alias [string]`
Stocké dans une string
Remplace la location dans le path de la ressource demandée. Par exemple avec:
```
location /i/ {
    alias /data/w3/images/;
}
```
à la requête de “/i/top.gif”, le fichier /data/w3/images/top.gif sera envoyé.
Remplace la directive root si présente.
Non affectée par l'héritage
Valeur si directive absente: "" (empty string) (ignorer la directive si c'est le cas)

### Directives communes à Server et Location
- **Root**
`root [path]`
Stocké dans une string. Comme alias, mais ne remplace pas la location. Si dans une location, celle ci est ajoutée en prefix.
Dans l'exemple du dessus, cela donnerait ` /data/w3/images/i/top.gif `
Valeur si directive absente: "./html"

- **Index**
`index [path] [...]`
Stocké dans une `list<string>`
Les index sont parcourus dans l'ordre et le premier trouvé est envoyé.
Valeur si directive absente: "index.html"

- **Autoindex**
`autoindex [on] | [off]`
Stocké dans un `bool`
Active ou désactive la navigation dans le "directory listing"
Valeur si directive absente: off

- **Client_max_body_size**
`client_max_body_size [size]`
Stocké dans un `ulong`
Taille limite du body du client. Pas de limite si égal à 0.
Valeur si directive absente: 1000000

- **Error_page**
`error_page [error_num] [...] [page]`
Stocké dans une `map<string, string>`
Définit la page à envoyer pour la ou les erreurs correspondantes
Valeur si directive absente: empty()

- **Allow_method**
`allow_method [GET, POST ou DELETE] [...]`
Stocké dans un vector<bool> accessible via les fonctions is_allowed_get(), is_allowed_post(), is_allowed_delete()
Liste les méthode autorisées
Valeur si directive absente: Toutes autorisées
Si la directive est présente dans un contexte, toutes les méthodes qui n'y sont pas explicitement autorisées seront interdites

- **Set_cgi**
`set_cgi [path] [type]`
Stocké dans une paire de string. Le type désigne l'extension des fichiers qui seront traités par cgi. Cette extension doit commencer par un point. 
Valeur si directive absente: path: `./bin/php-cgi` type: `.php`

