# 🎤 Sonomètre Classe

Un sonomètre visuel conçu pour être vidéoprojeté en classe, permettant aux élèves de s'auto-réguler sur le niveau sonore.

![Aperçu du sonomètre](https://img.shields.io/badge/Version-1.0-green) ![License](https://img.shields.io/badge/License-MIT-blue) ![HTML5](https://img.shields.io/badge/HTML5-CSS3-orange)

## ✨ Fonctionnalités

- **Affichage visuel intuitif** : Cercle coloré vert → orange → rouge selon le niveau sonore
- **Emojis et messages dynamiques** : Feedback visuel encourageant pour les élèves
- **Aucune valeur numérique** : Affichage 100% visuel, adapté aux enfants
- **Réglages masqués** : Les paramètres sont cachés pour éviter que les élèves ne voient les ajustements
- **Responsive** : S'adapte aux écrans PC, tablettes et mobiles
- **Démarrage automatique** : Se lance dès que l'autorisation du micro est accordée

## 🎛️ Paramètres ajustables

| Paramètre | Description |
|-----------|-------------|
| **Sensibilité** | Amplifie ou atténue le signal audio capté |
| **Réactivité** | Lisse les pics sonores (un claquement de main) ou réagit à tous les sons |
| **Source audio** | Permet de choisir le microphone utilisé |
| **Alarme sonore** | Option pour émettre deux bips quand le niveau atteint 100% |

## 🚀 Installation

### Option 1 : Téléchargement direct
1. Téléchargez le fichier `index.html`
2. Ouvrez-le dans un navigateur moderne (Chrome, Firefox, Edge, Safari)

### Option 2 : Hébergement sur serveur
1. Copiez `index.html` sur votre serveur web
2. Accédez à l'URL depuis n'importe quel appareil

### Option 3 : Utilisation locale
```bash
git clone https://github.com/VOTRE_USERNAME/sonometre-classe.git
cd sonometre-classe
# Ouvrez index.html dans votre navigateur
```

## 📖 Utilisation

1. **Premier lancement** : Cliquez n'importe où pour autoriser l'accès au microphone
2. **Vidéoprojection** : Projetez la page au tableau pour que toute la classe voie
3. **Ajustement** : Cliquez sur "⚙️ Ajuster la sensibilité" pour régler les paramètres
4. **Fermeture des réglages** : Cliquez en dehors du panneau pour le masquer

## 🎨 Indicateurs visuels

| Couleur | Signification | Emoji |
|---------|---------------|-------|
| 🟢 Vert | Niveau sonore acceptable | 😊 👍 ✨ 🌟 |
| 🟠 Orange | Attention, ça devient bruyant | 🤫 😐 👀 |
| 🔴 Rouge | Trop fort ! | 🔇 🛑 ⚠️ |

## 💡 Conseils d'utilisation

- **Positionnement du micro** : Placez le micro au centre de la classe si possible
- **Calibration** : Ajustez la sensibilité en fonction de l'acoustique de votre salle
- **Réactivité** : Mettez le curseur vers la gauche pour ignorer les bruits ponctuels (chute d'objet, éternuement)
- **Micro externe** : Un micro USB ou jack externe captera mieux qu'un micro intégré d'ordinateur portable

## 🔧 Compatibilité

- ✅ Chrome (recommandé)
- ✅ Firefox
- ✅ Edge
- ✅ Safari
- ✅ Opera
- ⚠️ Nécessite HTTPS ou localhost pour l'accès au microphone

## 📱 Responsive Design

L'application s'adapte automatiquement à la taille de l'écran :
- Vidéoprojecteur / Grand écran
- Tablette
- Smartphone

## 🔒 Confidentialité

- **Aucune donnée transmise** : Tout le traitement audio se fait localement dans le navigateur
- **Pas d'enregistrement** : Le son n'est jamais enregistré ni stocké
- **Pas de serveur** : L'application fonctionne entièrement côté client

## ❤️ Soutenir le projet

Si cette application vous est utile, vous pouvez soutenir mon travail :

👉 [Tipeee - MaxTechno](https://fr.tipeee.com/maxtechno/)

## 📄 Licence

Ce projet est sous licence MIT. Vous êtes libre de l'utiliser, le modifier et le redistribuer.

## 🐛 Signaler un bug

Si vous rencontrez un problème, ouvrez une [issue](https://github.com/VOTRE_USERNAME/sonometre-classe/issues) en décrivant :
- Le navigateur utilisé
- Le système d'exploitation
- Les étapes pour reproduire le bug

---

Créé avec ❤️ par **Max** pour les enseignants et leurs élèves.
