# journal-of-physics-reviews-
<!DOCTYPE html>
<html lang="fr">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Journal of Physics Reviews</title>
    
    <script src="https://polyfill.io/v3/polyfill.min.js?features=es6"></script>
    <script id="MathJax-script" async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/html2pdf.js/0.10.1/html2pdf.bundle.min.js"></script>
    
    <style>
        :root {
            --primary: #7451eb;
            --secondary: #1d2d35;
            --bg-color: #f5f7f9;
            --text-muted: #767676;
            --accent-green: #2ecc71;
            --accent-blue: #3498db;
            --danger: #e74c3c;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            margin: 0;
            background-color: var(--bg-color);
            color: var(--secondary);
        }

        /* Navigation */
        nav {
            background: white;
            padding: 15px 50px;
            box-shadow: 0 2px 4px rgba(0,0,0,0.05);
            display: flex;
            justify-content: space-between;
            align-items: center;
            position: sticky;
            top: 0;
            z-index: 1000;
        }

        .logo { font-weight: bold; color: var(--primary); font-size: 1.5rem; }

        .nav-links button {
            background: none; border: none; padding: 10px 15px;
            cursor: pointer; font-weight: bold; color: var(--secondary);
        }

        .nav-links button:hover { color: var(--primary); }

        /* Header Visuel */
        .site-header {
            height: 250px;
            background-image: url('https://images.unsplash.com/photo-1464802686167-b939a67e06a1?q=80&w=2070&auto=format&fit=crop');
            background-size: cover;
            background-position: center;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-align: center;
        }

        .header-overlay {
            background: rgba(0, 0, 0, 0.6);
            padding: 20px 40px;
            border-radius: 10px;
        }

        /* Onglets */
        .tab-content { display: none; }
        .tab-content.active { display: block; animation: fadeIn 0.5s; }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(10px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .main-container {
            max-width: 850px;
            margin: 30px auto;
            padding: 0 20px;
        }

        .card {
            background: white; padding: 25px; border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05); margin-bottom: 25px;
        }

        /* Articles & Feed */
        .article-card {
            background: white; padding: 25px; border-radius: 10px;
            margin-bottom: 25px; border-left: 5px solid var(--primary);
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
            white-space: pre-wrap;
        }

        .publish-btn { background: var(--primary); color: white; border: none; padding: 12px 25px; border-radius: 25px; cursor: pointer; font-weight: bold; }
        
        input, textarea {
            width: 100%; padding: 12px; margin: 10px 0;
            border: 1px solid #ddd; border-radius: 5px; box-sizing: border-box;
        }

        /* Commentaires */
        .comment-item {
            font-size: 0.85rem; background: #f8f9fa; padding: 10px;
            border-radius: 5px; margin-top: 8px; border-left: 3px solid #ddd;
        }

        /* Biographie */
        .profile-pic {
            width: 100px; height: 100px; background: var(--primary); color: white;
            border-radius: 50%; margin: 0 auto 15px; display: flex;
            align-items: center; justify-content: center; font-size: 1.5rem;
        }
    </style>
</head>
<body>

<nav>
    <div class="logo">Journal of physics reviews </div>
    <div class="nav-links">
        <button onclick="showTab('articles')">Publications</button>
        <button onclick="showTab('bio')">A propos de moi</button>
    </div>
</nav>

<header class="site-header">
    <div class="header-overlay">
        <h1>Exploration des Lois de l'Univers</h1>
        <h5>Bienvenue sur le site où vous pouvez venir pour :
  <ul>
      <li>repondre à certaines questions qui vous torturaient la tête </li>
      <li>developper votre curiosité scientifique </li>
      <li>ou juste passer du bon temps </li>
  </ul> </h5>
    </div>
</header>

<div class="main-container">
    
    <div id="bio" class="tab-content">
        <div class="card">
            <div class="profile-pic">Guest</div>
            <h2 style="text-align: center;">Mosesy Lucil </h2>
            <p style="text-align: center; color: var(--primary); font-weight: bold;">Ado de 15 ans passionné de Physique Théorique  </p>
            <hr style="border: 0; border-top: 1px solid #eee; margin: 20px 0;">
            <p>Bienvenue! Je partage ici mes recherches sur les lois qui régissent l'Univers et notre quotidien. Je ne suis pas spécialisé dans un domaine particulier, je réalise ces expériences à partir de questions que je me pose.</p>
            <p style="color: var(--danger); font-weight: bold; font-size: 0.9rem; margin-top: 20px;">
                ⚠️ Tout ce qui est écrit ici est toujours à remettre en question. Je ne suis pas un expert pour l'instant. FAITES ÉGALEMENT DES RECHERCHES DE VOTRE CÔTÉ.
            </p>
     <h6>Passionné d'astrophysique et de Quasars à 11 ans puis séduit par le principe d'incertitude d'heiseinberg.<br> J'ai crée ce site non seulement pour pouvoir partager avec vous mon amour pour la comprehension et la recherche mais aussi pour pouvoir realisé mon plus grand rêve: Devenir un très grand physien </h6>
        </div>
    </div>

    <div id="articles" class="tab-content active">
        <section class="card">
            <h3>Publier une réflexion</h3>
            <input type="text" id="postTitle" placeholder="Titre de l'article">
            <textarea id="postContent" rows="5" placeholder="Votre théorie... (LaTeX supporté : $$E=mc^2$$)"></textarea>
            <button class="publish-btn" onclick="saveArticle()">Publier sur le flux</button>
        </section> /* pour le truc

        <div style="display: flex; gap: 10px; margin-bottom: 20px;">
            <button onclick="exportToTXT()" style="background: var(--accent-green); color:white; border:none; padding:8px 15px; border-radius:5px; cursor:pointer;">Exporter TXT</button>
            <button onclick="exportToPDF()" style="background: var(--accent-blue); color:white; border:none; padding:8px 15px; border-radius:5px; cursor:pointer;">Exporter PDF</button>
        </div>

        <div id="feed"></div>
    </div>
    <input type="file" id="fileImporter" accept="image/*, .pdf" onchange="handleFile()">
<div id="preview"></div>
</div>

<script>
    document.addEventListener('DOMContentLoaded', displayArticles);

    function showTab(tabId) {
        document.querySelectorAll('.tab-content').forEach(tab => tab.classList.remove('active'));
        document.getElementById(tabId).classList.add('active');
    }

    function saveArticle() {
        const title = document.getElementById('postTitle').value;
        const content = document.getElementById('postContent').value;
        
        if (!title.trim() || !content.trim()) return alert("Champs vides !");

        const articles = JSON.parse(localStorage.getItem('myArticles')) || [];
        articles.unshift({ id: Date.now(), title, content, comments: [] });
        localStorage.setItem('myArticles', JSON.stringify(articles));

        document.getElementById('postTitle').value = '';
        document.getElementById('postContent').value = '';
        displayArticles();
    }

    function deleteArticle(id) {
        if (confirm("Supprimer cet article ?")) {
            let articles = JSON.parse(localStorage.getItem('myArticles')) || [];
            articles = articles.filter(art => art.id !== id);
            localStorage.setItem('myArticles', JSON.stringify(articles));
            displayArticles();
        }
    }

    function addComment(articleId) {
        const input = document.getElementById(`input-${articleId}`);
        const text = input.value;
        if (!text.trim()) return;

        let articles = JSON.parse(localStorage.getItem('myArticles')) || [];
        articles = articles.map(art => {
            if (art.id === articleId) {
                if (!art.comments) art.comments = [];
                art.comments.push(text);
            }
            return art;
        });

        localStorage.setItem('myArticles', JSON.stringify(articles));
        displayArticles();
    }

    function displayArticles() {
        const feed = document.getElementById('feed');
        const articles = JSON.parse(localStorage.getItem('myArticles')) || [];
        
        feed.innerHTML = articles.length > 0 ? '<h2>Articles récents</h2>' : '<p>Aucun article.</p>';
        
        articles.forEach(art => {
            const articleDiv = document.createElement('div');
            articleDiv.className = 'article-card';
            
            let commentsHTML = (art.comments || []).map(c => `<div class="comment-item"><strong>Note :</strong> ${c}</div>`).join('');

            articleDiv.innerHTML = `
                <div style="display: flex; justify-content: space-between;">
                    <h3 style="margin:0; color:var(--primary);">${art.title}</h3>
                    <button onclick="deleteArticle(${art.id})" style="background:var(--danger); color:white; border:none; padding:5px 10px; border-radius:5px; cursor:pointer;">🗑️</button>
                </div>
                <div style="margin: 15px 0;">${art.content}</div>
                <div style="background: #fdfdfd; padding: 10px; border-radius: 8px; border: 1px dashed #ddd;">
                    <h4 style="margin: 0 0 10px 0; font-size: 0.9rem;">Commentaires / Notes</h4>
                    ${commentsHTML}
                    <div style="display: flex; gap: 5px; margin-top: 10px;">
                        <input type="text" id="input-${art.id}" placeholder="Ajouter une note..." style="margin:0; padding:5px; font-size:0.8rem;">
                        <button onclick="addComment(${art.id})" style="background:var(--secondary); color:white; border:none; padding:5px 10px; border-radius:5px; cursor:pointer; font-size:0.8rem;">Ajouter</button>
                    </div>
                </div>
            `;
            feed.appendChild(articleDiv);
        });

        if (window.MathJax && MathJax.typesetPromise) MathJax.typesetPromise();
    }

    function exportToTXT() {
        const articles = JSON.parse(localStorage.getItem('myArticles')) || [];
        if (articles.length === 0) return alert("Rien à exporter.");
        let txt = "JOURNAL DE PHYSIQUE\n\n";
        articles.forEach(art => txt += `TITRE: ${art.title}\nCONTENU:\n${art.content}\n\n`);
        const blob = new Blob([txt], { type: "text/plain" });
        const a = document.createElement("a");
        a.href = URL.createObjectURL(blob);
        a.download = "journal.txt";
        a.click();
    }

    function exportToPDF() {
        const element = document.getElementById('feed');
        if (!element.hasChildNodes()) return alert("Rien à exporter.");
        html2pdf().from(element).save('journal_physique.pdf');
    }
function handleFile() {
    const file = document.getElementById('fileImporter').files[0];
    const preview = document.getElementById('preview');

    if (file) {
        const reader = new FileReader();

        reader.onload = function(e) {
            // Si c'est une image, on l'affiche
            if (file.type.startsWith('image/')) {
                preview.innerHTML = `<img src="${e.target.result}" style="max-width:100%; border-radius:10px;">`;
            } else if (file.type === 'application/pdf') {
                preview.innerHTML = `<p>Fichier PDF détecté : ${file.name}</p>`;
            }
        };

        reader.readAsDataURL(file); // Cette fonction lance la lecture
    }
}
</script>

</body>
</html>