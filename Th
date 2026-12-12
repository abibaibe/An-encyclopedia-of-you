
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Friendship Encyclopedia</title>

<style>
:root {
    --clockwork: #72583E;
    --cedar: #7C7960;
    --latte: #DBC4A5;
    --olive: #44422D;
    --cafe: #443223;
    --mauve: #755151;
    --weathered: #A08670;
    --linen: #FFF9F3;
}

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
}

body {
    background: var(--linen);
    color: var(--cafe);
    font-family: Georgia, serif;
    line-height: 1.7;
}

/* HEADER */

header {
    padding: 25px 5%;
    background: var(--linen);
    border-bottom: 1px solid var(--weathered);
}

.header {
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 20px;
}

header h1 {
    font-size: clamp(25px, 4vw, 42px);
    color: var(--cafe);
}

header p {
    color: var(--clockwork);
    font-style: italic;
}

.search {
    padding: 11px;
    border: 1px solid var(--weathered);
    background: white;
    border-radius: 4px;
}

/* NAVIGATION */

nav {
    background: var(--olive);
    padding: 13px;
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
}

nav a {
    color: var(--linen);
    text-decoration: none;
}

nav a:hover {
    color: var(--latte);
    text-decoration: underline;
}

/* BIRTHDAY BANNER */

.banner {
    background: var(--mauve);
    color: var(--linen);
    padding: 12px;
    text-align: center;
    letter-spacing: 1px;
}

/* PAGE LAYOUT */

.container {
    display: grid;
    grid-template-columns: 210px minmax(0, 1fr) 230px;
    gap: 25px;
    max-width: 1450px;
    margin: auto;
    padding: 35px 4%;
}

/* SIDEBARS */

.sidebar {
    background: #F1E5D6;
    border: 1px solid var(--weathered);
    padding: 18px;
    height: fit-content;
}

.sidebar h3 {
    color: var(--olive);
    border-bottom: 2px solid var(--clockwork);
    margin-bottom: 12px;
}

.sidebar a {
    display: block;
    color: var(--clockwork);
    padding: 4px 0;
    text-decoration: none;
}

.sidebar a:hover {
    text-decoration: underline;
}

/* ARTICLE */

article h2 {
    font-size: 48px;
    border-bottom: 2px solid var(--clockwork);
    color: var(--cafe);
}

.subtitle {
    font-style: italic;
    color: var(--mauve);
    margin-bottom: 20px;
}

article p {
    margin: 12px 0;
}

article h3 {
    font-size: 25px;
    color: var(--olive);
    border-bottom: 1px solid var(--weathered);
    margin-top: 35px;
    margin-bottom: 12px;
}

/* INFORMATION TABLE */

.infobox {
    width: 100%;
    border-collapse: collapse;
    background: #F1E5D6;
    margin: 25px 0;
}

.infobox th {
    background: var(--clockwork);
    color: var(--linen);
    padding: 12px;
}

.infobox td {
    border: 1px solid var(--weathered);
    padding: 9px;
}

/* MEMORY CARDS */

.memory {
    background: #F1E5D6;
    border-left: 5px solid var(--mauve);
    padding: 18px;
    margin: 18px 0;
}

.memory h4 {
    color: var(--mauve);
}

/* PHOTO ARCHIVE */

.gallery {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 15px;
    margin-top: 20px;
}

.photo {
    background: var(--latte);
    padding: 10px;
    border: 1px solid var(--weathered);
    text-align: center;
}

.photo-placeholder {
    background: var(--cedar);
    min-height: 130px;
    display: grid;
    place-items: center;
    color: var(--linen);
}

/* BIRTHDAY */

.birthday {
    background: var(--mauve);
    color: var(--linen);
    padding: 25px;
    text-align: center;
    margin-top: 20px;
}

.birthday h3 {
    color: var(--linen);
    border: none;
}

/* FOOTER */

footer {
    background: var(--olive);
    color: var(--linen);
    text-align: center;
    padding: 25px;
    margin-top: 40px;
}

/* MOBILE */

@media (max-width: 900px) {
    .container {
        grid-template-columns: 1fr;
    }

    .header {
        flex-direction: column;
        align-items: flex-start;
    }

    .sidebar {
        width: 100%;
    }

    .gallery {
        grid-template-columns: 1fr;
    }
}
</style>
</head>

<body>

<header>
    <div class="header">
        <div>
            <h1>The Friendship Encyclopedia</h1>
            <p>A comprehensive record of one extraordinary person.</p>
        </div>

        <input
            class="search"
            type="search"
            placeholder="Search this archive..."
        >
    </div>
</header>

<nav>
    <a href="#home">Home</a>
    <a href="#biography">Biography</a>
    <a href="#memories">Memories</a>
    <a href="#archive">Archive</a>
    <a href="#birthday">Birthday Edition</a>
</nav>

<div class="banner">
    ✦ THE BIRTHDAY EDITION — A NEW CHAPTER ✦
</div>

<div class="container">

    <aside class="sidebar">
        <h3>Contents</h3>

        <a href="#biography">1. Biography</a>
        <a href="#early-life">2. Early Life</a>
        <a href="#education">3. Education</a>
        <a href="#personality">4. Personality</a>
        <a href="#friendship">5. Friendship History</a>
        <a href="#memories">6. Memories</a>
        <a href="#achievements">7. Achievements</a>
        <a href="#fun-facts">8. Fun Facts</a>
        <a href="#archive">9. Photo Archive</a>
        <a href="#birthday">10. Birthday Tribute</a>
    </aside>

    <main id="home">
        <article>

            <h2>Abi ♡</h2>

            <p class="subtitle">
                Biography · Friendship · Memories · Personal Archive
            </p>

            <p>
                Welcome to the Friendship Encyclopedia, a collection
                dedicated to documenting the life, personality,
                experiences and memorable moments of one extraordinary
                individual.
            </p>

            <table class="infobox">
                <tr>
                    <th colspan="2">Personal Information</th>
                </tr>
                <tr>
                    <td><strong>Full Name</strong></td>
                    <td>[Insert name]</td>
                </tr>
                <tr>
                    <td><strong>Date of Birth</strong></td>
                    <td>[Insert date]</td>
                </tr>
                <tr>
                    <td><strong>Known For</strong></td>
                    <td>Being unforgettable</td>
                </tr>
                <tr>
                    <td><strong>Edition</strong></td>
                    <td>Birthday edition</td>
                </tr>
            </table>

            <h3 id="biography">1. Biography</h3>
            <p>
                Every remarkable story has a beginning. This section
                explores the life and journey of our featured individual.
            </p>

            <h3 id="early-life">2. Early Life</h3>
            <p>
                A look into childhood, early experiences and the events
                that helped shape the person we know today.
            </p>

            <h3 id="education">3. Education</h3>
            <p>
                A chronological record of educational experiences,
                important milestones and personal development.
            </p>

            <h3 id="personality">4. Personality</h3>
            <p>
                An examination of the characteristics, habits,
                humour and qualities that make this individual unique.
            </p>

            <h3 id="friendship">5. Friendship History</h3>
            <p>
                The history of a friendship, including its beginning,
                significant moments and everything in between.
            </p>

            <h3 id="memories">6. Notable Memories</h3>

            <div class="memory">
                <h4>Memory No. 001</h4>
                <p>[Insert a favourite memory.]</p>
            </div>

            <div class="memory">
                <h4>Memory No. 002</h4>
                <p>[Insert another unforgettable moment.]</p>
            </div>

            <h3 id="achievements">7. Achievements</h3>
            <p>
                A collection of accomplishments, milestones
                and personal victories.
            </p>

            <h3 id="fun-facts">8. Fun Facts</h3>
            <p>
                Lesser-known information, interesting observations
                and amusing discoveries.
            </p>

            <h3 id="archive">9. Photographic Archive</h3>

            <div class="gallery">
                <div class="photo">
                    <div class="photo-placeholder">Photo 001</div>
                    <p>Memory caption goes here.</p>
                </div>

                <div class="photo">
                    <div class="photo-placeholder">Photo 002</div>
                    <p>Another memory goes here.</p>
                </div>
            </div>

            <h3 id="birthday">10. Birthday Tribute</h3>

            <div class="birthday">
                <h3>Happy Birthday! ♡</h3>
                <p>
                    May this new chapter bring happiness,
                    beautiful experiences and countless
                    reasons to smile.
                </p>
            </div>

        </article>
    </main>

    <aside class="sidebar">
        <h3>In This Article</h3>

        <a href="#early-life">Early Life</a>
        <a href="#friendship">Friendship History</a>
        <a href="#memories">Notable Memories</a>
        <a href="#achievements">Achievements</a>
        <a href="#archive">Photo Archive</a>
        <a href="#birthday">Birthday Tribute</a>

        <div class="birthday">
            <h3>A Special Note</h3>
            <p>
                Some people make ordinary moments extraordinary.
            </p>
        </div>
    </aside>

</div>

<footer>
    <p>The Friendship Encyclopedia</p>
    <p>A birthday edition · Made with love ♡</p>
</footer>

</body>
</html>
