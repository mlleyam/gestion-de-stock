<template>
  <div class="app">
    <div class="header-row">
      <h1>Articles</h1>
      <button class="btn-primary" @click="ouvrirFormulaire()">+ Nouvel article</button>
    </div>

    <input
      type="text"
      v-model="recherche"
      placeholder="Rechercher un article..."
      class="search-input"
    />

    <table>
      <thead>
        <tr>
          <th>Nom</th><th>Catégorie</th><th>Quantité</th><th>Prix unitaire</th><th></th>
        </tr>
      </thead>
      <tbody>
        <tr v-for="p in produitsFiltres" :key="p.id">
          <td>{{ p.nom }}</td>
          <td>{{ p.categorie }}</td>
          <td>{{ p.quantite }}</td>
          <td>{{ p.prix.toLocaleString() }} FCFA</td>
          <td class="actions">
            <button class="btn-icon" @click="ouvrirFormulaire(p)">Modifier</button>
            <button class="btn-icon danger" @click="supprimerProduit(p.id)">Supprimer</button>
          </td>
        </tr>
        <tr v-if="!produitsFiltres.length">
          <td colspan="5" class="muted">Aucun article trouvé.</td>
        </tr>
      </tbody>
    </table>

    <!-- Formulaire ajout / modification -->
    <div v-if="formulaireOuvert" class="modal-overlay" @click.self="fermerFormulaire">
      <div class="modal">
        <h2>{{ produitEnEdition.id ? 'Modifier' : 'Nouvel' }} article</h2>

        <div class="form-field">
          <label>Nom</label>
          <input type="text" v-model="produitEnEdition.nom" />
        </div>
        <div class="form-field">
          <label>Catégorie</label>
          <input type="text" v-model="produitEnEdition.categorie" />
        </div>
        <div class="form-field">
          <label>Quantité</label>
          <input type="number" v-model.number="produitEnEdition.quantite" min="0" />
        </div>
        <div class="form-field">
          <label>Prix unitaire (FCFA)</label>
          <input type="number" v-model.number="produitEnEdition.prix" min="0" />
        </div>

        <p v-if="erreurFormulaire" class="erreur">{{ erreurFormulaire }}</p>

        <div class="modal-actions">
          <button class="btn-secondary" @click="fermerFormulaire">Annuler</button>
          <button class="btn-primary" @click="enregistrerProduit">Enregistrer</button>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, computed, watch } from 'vue'

// --- Données produits (persistées dans localStorage) ---
const produits = ref(JSON.parse(localStorage.getItem('stock_produits') || '[]'))

watch(produits, (val) => {
  localStorage.setItem('stock_produits', JSON.stringify(val))
}, { deep: true })

// --- Recherche ---
const recherche = ref('')
const produitsFiltres = computed(() => {
  const q = recherche.value.toLowerCase()
  return produits.value.filter(p =>
    p.nom.toLowerCase().includes(q) || p.categorie.toLowerCase().includes(q)
  )
})

// --- Formulaire produit (ajout / modification) ---
const formulaireOuvert = ref(false)
const erreurFormulaire = ref('')
const produitEnEdition = reactive({
  id: null,
  nom: '',
  categorie: '',
  quantite: 0,
  prix: 0,
})

function ouvrirFormulaire(produit = null) {
  erreurFormulaire.value = ''
  if (produit) {
    Object.assign(produitEnEdition, produit)
  } else {
    Object.assign(produitEnEdition, { id: null, nom: '', categorie: '', quantite: 0, prix: 0 })
  }
  formulaireOuvert.value = true
}

function fermerFormulaire() {
  formulaireOuvert.value = false
}

function enregistrerProduit() {
  if (!produitEnEdition.nom.trim()) {
    erreurFormulaire.value = "Le nom de l'article est obligatoire."
    return
  }
  if (produitEnEdition.quantite < 0 || produitEnEdition.prix < 0) {
    erreurFormulaire.value = 'Les valeurs ne peuvent pas être négatives.'
    return
  }

  if (produitEnEdition.id) {
    // Modification d'un article existant
    const index = produits.value.findIndex(p => p.id === produitEnEdition.id)
    produits.value[index] = { ...produitEnEdition }
  } else {
    // Ajout d'un nouvel article
    produits.value.push({ ...produitEnEdition, id: Date.now() })
  }
  fermerFormulaire()
}

function supprimerProduit(id) {
  if (confirm('Supprimer cet article ?')) {
    produits.value = produits.value.filter(p => p.id !== id)
  }
}
</script>

<style scoped>
* { box-sizing: border-box; }

.app {
  font-family: -apple-system, Segoe UI, Roboto, Arial, sans-serif;
  background: #F5F5F4;
  min-height: 100vh;
  padding: 32px 40px;
}

h1 { font-size: 20px; font-weight: 600; margin: 0; color: #2C2C2A; }

.header-row {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-bottom: 16px;
}

/* Recherche */
.search-input {
  width: 100%;
  max-width: 320px;
  padding: 8px 12px;
  border: 1px solid #D3D1C7;
  border-radius: 8px;
  font-size: 13px;
  margin-bottom: 16px;
  font-family: inherit;
}

/* Table */
table {
  width: 100%;
  border-collapse: collapse;
  background: #fff;
  border: 1px solid #E5E5E3;
  border-radius: 10px;
  overflow: hidden;
}
th, td {
  padding: 10px 14px;
  text-align: left;
  font-size: 13px;
  border-bottom: 1px solid #EEEDEA;
}
th { background: #FAFAF9; color: #5F5E5A; font-weight: 600; }
.actions { display: flex; gap: 6px; }

/* Boutons */
.btn-primary {
  background: #2C2C2A;
  color: #fff;
  border: none;
  border-radius: 8px;
  padding: 8px 16px;
  font-size: 13px;
  cursor: pointer;
}
.btn-primary:hover { background: #444442; }
.btn-secondary {
  background: #fff;
  border: 1px solid #D3D1C7;
  border-radius: 8px;
  padding: 8px 16px;
  font-size: 13px;
  cursor: pointer;
}
.btn-icon {
  background: transparent;
  border: 1px solid #D3D1C7;
  border-radius: 6px;
  padding: 4px 10px;
  font-size: 12px;
  cursor: pointer;
}
.btn-icon.danger { color: #C0392B; border-color: #E8B4B0; }

/* Modal formulaire */
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0,0,0,0.3);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 20;
}
.modal {
  background: #fff;
  border-radius: 12px;
  padding: 24px;
  width: 360px;
  max-width: 90vw;
}
.modal h2 { margin-top: 0; }
.modal-actions {
  display: flex;
  justify-content: flex-end;
  gap: 8px;
  margin-top: 16px;
}

/* Formulaire */
.form-field { margin-bottom: 12px; }
.form-field label {
  display: block;
  font-size: 12px;
  color: #5F5E5A;
  margin-bottom: 4px;
}
.form-field input {
  width: 100%;
  padding: 8px 10px;
  border: 1px solid #D3D1C7;
  border-radius: 8px;
  font-size: 13px;
  font-family: inherit;
}

.muted { color: #9C9A93; font-size: 13px; }
.erreur { color: #C0392B; font-size: 12px; margin: 8px 0; }
</style>