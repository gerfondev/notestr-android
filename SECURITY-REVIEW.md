# Revue de sécurité — Notestr Android 4.1.2

Le contrôle des dépendances et ses limites sont consignés dans [`security/release-4.1.2-review.md`](security/release-4.1.2-review.md). La fermeture Maven résolue ne présente pas d’avis OSV correspondant aux versions. Réserve ouverte : le fork Rust local de `nostr-sdk` 0.45.1 n’a pas pu être reconstruit ni audité transitivement faute d’outils Rust/NDK ; le rapport décrit son exposition et cette revue n’est pas exhaustive.

L’APK final Android `4.1.2` (versionCode 91) affiche le relais et le motif d’un échec de synchronisation ; l’envoi reste conditionné à une lecture complète des relais. Le contrôle de l’APK et les limites sont consignés dans [`security/release-4.1.2-review.md`](security/release-4.1.2-review.md). APK non débogable, signature v2 vérifiée, contrôle ciblé de confidentialité sans correspondance. Le flux a été confirmé par l’utilisateur avec la bêta 90 ; le build final 91 n’a pas été réinstallé séparément.
