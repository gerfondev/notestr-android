# Contrôle de sécurité et de confidentialité — Android 4.1.2

Date du contrôle : 5 décembre 2026. Contrôle du paquet préparé pour la release.

## Versions et contrôles

- Android Gradle Plugin 9.5.3, Gradle 9.9.3 (distribution vérifiée par SHA-256 officiel), Kotlin 2.5.0, compileSdk 36.1.
- Bibliothèques AndroidX mises à jour dans la combinaison compatible avec l’API stable disponible ; Lifecycle 2.10.0 reste retenu, car la version suivante demande l’API 37, non disponible dans le canal SDK stable utilisé.
- 87 coordonnées Maven effectivement résolues interrogées version par version sur OSV.dev : aucun avis associé à ces versions au moment du contrôle.
- DOMPurify 3.5.1 vérifié contre l’intégrité publiée par npm ; ressource intégrée remplacée.
- `clean assembleRelease` : réussi pour le code synchronisation et la version finale ; les tests automatisés n’ont pas été relancés pour ce correctif. L’utilisateur a confirmé le fonctionnement sur le candidat bêta 90, construit avec le même code de synchronisation.
- APK : `Notestr-Android-4.1.2.apk`, versionCode 91, 27 104 248 octets, SHA-256 `4219a9b76d7b0b00f6292243e3a558b69d58405ffbb3ed42ea241b49daec9dbb`.
- `apksigner verify` réussi avec signature APK v2 ; le manifeste ne définit pas `android:debuggable` (valeur par défaut false). Empreinte SHA-256 du certificat signataire : `8de9e60e3088c01bdf9c51695a1e06c7af0e89099e8d9800dc58c1bead3e63d8`.

## Confidentialité

Contrôle ciblé de 257 fichiers source suivis et des 499 entrées de l’APK : aucune correspondance pour les motifs recherchés (chemin personnel du propriétaire, identifiants Nostr `npub`/`nsec`, préfixes connus de jetons GitHub). L’intégrité ZIP, le manifeste APK et la signature ont été vérifiés. Le contrôle par motifs n’est pas une analyse exhaustive de toutes les formes de données personnelles ; seuls les fichiers retenus dans le commit sont publiés.

L’historique Git contient des entrées d’auteur anciennes distinctes de l’identité générique actuelle du projet. Elles ne sont ni dans l’APK, ni dans l’archive applicative ; l’historique n’a pas été réécrit.

## Réserve native ouverte

L’AAR local `nostr-sdk-0.45.1-notestr.1` est un fork construit avec Rust. La version amont stable est plus récente, mais `rustc`, Cargo, les outils Rust/NDK et `cargo-audit` requis pour reconstruire et auditer ce fork ne sont pas disponibles dans cet environnement. La fermeture Maven ne couvre pas ce code natif. Ce composant traite les clés et opérations cryptographiques NIP-44, les signatures et la communication avec les relais : son exposition est donc importante. Aucune mise à jour du fork n’a été intégrée, car une mise à jour non reconstruite risquerait de casser la compatibilité et ne serait pas vérifiable. Aucun avis connu n’a été identifié dans les dépendances Maven contrôlées ; cela ne prouve pas l’absence de vulnérabilité dans le fork. Cette exception reste ouverte et l’audit n’est pas exhaustif.

## Validation restante

L’utilisateur a confirmé le fonctionnement du correctif avec la bêta 90. Le build final versionCode 91 n’a pas été installé séparément. Publication GitHub Android effectuée le 5 décembre 2026 : commit `602699f`, tag `v4.1.2`, [release publique](https://github.com/gerfondev/notestr-android/releases/tag/v4.1.2). L’APK et son fichier SHA-256 ont été téléchargés anonymement ; l’empreinte publique correspond au paquet contrôlé (`4219a9b76d7b0b00f6292243e3a558b69d58405ffbb3ed42ea241b49daec9dbb`) et sa signature v2 a été vérifiée.
