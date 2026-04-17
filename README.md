<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=yes">
    <title>Cinema Plus | Stream Anywhere</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', 'Helvetica Neue', system-ui, sans-serif;
        }
        body {
            background: #0b0b12;
            color: #fff;
            padding-bottom: 80px;
        }
        body::before {
            content: "";
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: radial-gradient(circle at 20% 30%, rgba(229, 9, 20, 0.12), #0b0b12);
            z-index: -1;
        }
        .navbar {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 20px 40px;
            background: rgba(15, 15, 25, 0.85);
            backdrop-filter: blur(12px);
            position: sticky;
            top: 0;
            z-index: 100;
            flex-wrap: wrap;
            gap: 15px;
            border-bottom: 1px solid rgba(229, 9, 20, 0.3);
        }
        .logo {
            font-size: 28px;
            font-weight: 900;
            background: linear-gradient(135deg, #FF3A3A, #FF8A4F);
            -webkit-background-clip: text;
            background-clip: text;
            color: transparent;
        }
        .logo span {
            font-size: 14px;
            color: #e50914;
            background: none;
        }
        .dropdown-container {
            display: flex;
            align-items: center;
            gap: 15px;
        }
        .category-dropdown {
            background: rgba(20, 20, 30, 0.9);
            border: 1px solid #e50914;
            color: white;
            padding: 10px 20px;
            border-radius: 30px;
            font-size: 14px;
            font-weight: 500;
            cursor: pointer;
            outline: none;
            backdrop-filter: blur(5px);
        }
        .search-section {
            display: flex;
            justify-content: center;
            margin: 20px 40px;
            gap: 15px;
            flex-wrap: wrap;
        }
        .search-section input {
            width: 100%;
            max-width: 400px;
            padding: 12px 25px;
            border-radius: 40px;
            border: 1px solid #e50914;
            background: rgba(20, 20, 30, 0.9);
            color: white;
            font-size: 15px;
            outline: none;
        }
        .search-section input::placeholder {
            color: #aaa;
        }
        .search-section button {
            background: #e50914;
            border: none;
            padding: 12px 30px;
            border-radius: 40px;
            color: white;
            font-weight: bold;
            cursor: pointer;
            transition: 0.2s;
        }
        .search-section button:hover {
            background: #ff3a2a;
            transform: scale(1.02);
        }
        .section {
            margin: 50px 0;
        }
        .section-title {
            font-size: 24px;
            font-weight: 700;
            margin: 0 40px 20px 40px;
            border-left: 4px solid #e50914;
            padding-left: 15px;
        }
        .slider {
            overflow-x: auto;
            overflow-y: hidden;
            white-space: nowrap;
            padding: 10px 40px;
            scroll-behavior: smooth;
            display: flex;
            gap: 15px;
            cursor: grab;
        }
        .slider:active {
            cursor: grabbing;
        }
        .slider::-webkit-scrollbar {
            height: 6px;
        }
        .slider::-webkit-scrollbar-track {
            background: #1a1a2a;
            border-radius: 10px;
        }
        .slider::-webkit-scrollbar-thumb {
            background: #e50914;
            border-radius: 10px;
        }
        .movie-card {
            display: inline-block;
            width: 180px;
            border-radius: 10px;
            overflow: hidden;
            background: #15151f;
            transition: transform 0.3s ease, box-shadow 0.2s;
            cursor: pointer;
            vertical-align: top;
            flex-shrink: 0;
            border: 1px solid rgba(229, 9, 20, 0.2);
        }
        .movie-card:hover {
            transform: scale(1.05);
            box-shadow: 0 15px 30px rgba(229, 9, 20, 0.3);
            border-color: #e50914;
        }
        .poster {
            aspect-ratio: 2 / 3;
            width: 100%;
            background-size: cover;
            background-position: center;
            position: relative;
        }
        .play-overlay {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background: #e50914cc;
            width: 40px;
            height: 40px;
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 18px;
            opacity: 0;
            transition: 0.2s;
            pointer-events: none;
        }
        .movie-card:hover .play-overlay {
            opacity: 1;
        }
        .movie-info {
            padding: 10px;
            background: #15151f;
        }
        .movie-title {
            font-weight: 600;
            font-size: 13px;
            margin-bottom: 3px;
        }
        .movie-year {
            font-size: 11px;
            color: #aaa;
        }
        .rating {
            font-size: 11px;
            color: #ffb43b;
            margin-top: 4px;
        }
        .details-screen {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: #0a0a0a;
            z-index: 300;
            overflow-y: auto;
            display: none;
        }
        .details-header {
            padding: 50px 20px 20px;
            background: linear-gradient(to bottom, #1f1f2f, #0a0a0a);
        }
        .back-btn {
            background: #333;
            display: inline-block;
            padding: 8px 18px;
            border-radius: 30px;
            margin-bottom: 20px;
            cursor: pointer;
            transition: 0.2s;
        }
        .back-btn:hover {
            background: #e50914;
        }
        .details-poster {
            width: 100%;
            height: 220px;
            background-size: cover;
            background-position: center;
            border-radius: 16px;
            margin-bottom: 15px;
        }
        .play-btn {
            background: linear-gradient(135deg, #e50914, #ff4a2a);
            margin: 20px;
            padding: 14px;
            text-align: center;
            border-radius: 40px;
            cursor: pointer;
            font-weight: bold;
            transition: 0.2s;
        }
        .play-btn:hover {
            transform: scale(1.02);
        }
        .no-results {
            text-align: center;
            padding: 50px;
            color: #aaa;
            display: none;
        }
        .bottom-nav {
            position: fixed;
            bottom: 0;
            background: rgba(10, 10, 16, 0.95);
            backdrop-filter: blur(20px);
            width: 100%;
            display: flex;
            justify-content: space-around;
            padding: 10px 20px 22px;
            border-top: 1px solid rgba(229, 9, 20, 0.3);
        }
        .nav-item {
            text-align: center;
            font-size: 12px;
            color: #aaa;
            cursor: pointer;
            transition: 0.2s;
        }
        .nav-item:hover {
            color: #e50914;
        }
        .nav-item.active {
            color: #e50914;
        }
        .nav-item span {
            font-size: 22px;
            display: block;
        }
        .toast-msg {
            position: fixed;
            bottom: 90px;
            left: 50%;
            transform: translateX(-50%);
            background: #e50914;
            padding: 8px 20px;
            border-radius: 30px;
            font-size: 13px;
            z-index: 200;
            display: none;
            white-space: nowrap;
        }
    </style>
</head>
<body>

<div class="navbar">
    <div class="logo">CINEMA PLUS <span>🎬</span></div>
    <div class="dropdown-container">
        <select id="categorySelect" class="category-dropdown">
            <option value="all">🏠 ALL</option>
            <option value="world">🌍 WORLD TV</option>
            <option value="turkish">🇹🇷 TURKISH</option>
            <option value="korean">🇰🇷 KOREAN</option>
            <option value="anime">🇯🇵 ANIME</option>
            <option value="movies">🎬 MOVIES</option>
        </select>
    </div>
</div>

<div class="search-section">
    <input type="text" id="searchInput" placeholder="🔍 Search for a movie or TV show...">
    <button id="searchBtn">Search</button>
    <button id="resetBtn" style="background:#333;">Reset</button>
</div>

<div id="allSectionsContainer"></div>
<div id="noResults" class="no-results">🚫 No results found. Try searching for something else.</div>

<div class="bottom-nav">
    <div class="nav-item active" data-nav="home"><span>🏠</span> HOME</div>
    <div class="nav-item" data-nav="search"><span>🔍</span> SEARCH</div>
    <div class="nav-item" data-nav="favorites"><span>❤️</span> FAVORITES</div>
</div>

<div id="toastMsg" class="toast-msg"></div>

<div id="detailsScreen" class="details-screen">
    <div class="details-header">
        <div class="back-btn" onclick="closeDetails()">← BACK</div>
        <div class="details-poster" id="detailPoster"></div>
        <div class="details-title" id="detailTitle" style="font-size: 24px; margin-bottom: 8px;"></div>
        <div class="details-year" id="detailYear"></div>
        <div class="rating" id="detailRating" style="margin: 10px 0;"></div>
        <p id="detailDescription" style="margin-top: 15px; line-height: 1.5; color: #ccc;"></p>
    </div>
    <div class="play-btn" onclick="showToast('This feature is coming soon')">▶ PLAY NOW</div>
</div>

<script>
    const moviesDB = {
        world: [
            { title: "Game of Thrones", year: "2011-2019", rating: "9.2", poster: "https://m.media-amazon.com/images/M/MV5BN2Y3ZWZmNGUtMDRjYy00Y2E4LTk5ZDQtNjAzNDVhMmU1ZjUwXkEyXkFqcGc@._V1_FMjpg_UX1102_.jpg", description: "Nine noble families fight for control over the lands of Westeros, while an ancient enemy returns after being dormant for thousands of years." },
            { title: "Breaking Bad", year: "2008-2013", rating: "9.5", poster: "https://m.media-amazon.com/images/M/MV5BYmQ4YWMxYjUtNjZmYi00MDQ1LWFjMjMtNjA5ZDdiYjdiODU5XkEyXkFqcGdeQXVyMTMzNDExODE5._V1_.jpg", description: "A high school chemistry teacher diagnosed with inoperable lung cancer turns to manufacturing and selling methamphetamine to secure his family's future." },
            { title: "Stranger Things", year: "2016-Present", rating: "8.7", poster: "https://m.media-amazon.com/images/M/MV5BMDZkYmVhNjMtNWU4MC00MDQxLWE3MjYtZGMzZWI1ZjhlOWJmXkEyXkFqcGdeQXVyMTkxNjUyNQ@@._V1_.jpg", description: "When a young boy vanishes, a small town uncovers a mystery involving secret experiments, terrifying supernatural forces, and one strange little girl." },
            { title: "The Witcher", year: "2019-Present", rating: "8.2", poster: "https://image.tmdb.org/t/p/original/7vjaCdMw15FEbXyLQTVa04URsPm.jpg", description: "Geralt of Rivia, a mutated monster-hunter for hire, journeys toward his destiny in a turbulent world where people often prove more wicked than beasts." },
            { title: "Peaky Blinders", year: "2013-2022", rating: "8.8", poster: "https://image.tmdb.org/t/p/original/bGZn5RVzMMXju4ev7xbl1aLdXqq.jpg⁠", description: "A gangster family epic set in 1919 Birmingham, England, centered on a gang who sew razor blades in the peaks of their caps." },
            { title: "dexter", year: "2006-2013", rating: "8.9", poster: "https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcQr36itlYRG02SwkBZLlzKFkDb4eqHfCN64GsyeaVmf8MFads05", description: "Dexter is a crime drama about Dexter Morgan, a forensic blood spatter analyst who secretly lives a double life as a vigilante serial killer, targeting criminals who escape justice while trying to hide his dark urges." },
            { title: "you", year: "2018-2024", rating: "7.7", poster: "https://m.media-amazon.com/images/M/MV5BMTVlYmRhMWQtNmE0Yi00ODM1LWEzMWEtNTQzZGZhODRmZTE0XkEyXkFqcGc@._V1_FMjpg_UX1200_.jpg", description: "You is a psychological thriller about a charming but dangerous man who becomes obsessed with the women he loves and goes to extreme lengths to control their lives." },
            { title: "better call saul", year: "2015-2022", rating: "9.0", poster: "https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcTG3TEEIpvFTY3C_vry9OmMmOT2r5-CthMXd21Uyc_0uBj_S-Hi", description: "The story of Jimmy McGill, a small-time lawyer struggling to find his way, and his slow transformation into the criminal lawyer Saul Goodman before meeting Walter White. It explores his relationship with his brother Chuck, his love for Kim Wexler, and his connection to the drug cartel." },
            { title: "better call saul", year: "2013-2020", rating: "8.5", poster: "https://cdn.discordapp.com/attachments/1494413192628273347/1494476833394130974/images.png?ex=69e2bf83&is=69e16e03&hm=ad1497b1d33cef81c0e0c731bfd01500a0ce136ae8c415bbaedcd30a42591e7e&", description: "Vikings is a historical drama that follows the legendary Viking warrior Ragnar Lothbrok and his sons as they raid, conquer, and explore new lands, while fighting for power, glory, and survival in a brutal medieval world." },
            { title: "better call saul", year: "2017-2020", rating: "8.7", poster: "https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcTnPXL0OklxeuT6B2J1jLwJX9Uhczxwa0SX27UiE6cj0GDFq0zO", description: "Dark is a German sci-fi thriller about a small town where the disappearance of two children uncovers a time-travel mystery that connects multiple families across different generations." },
            { title: "Invincible", year: "2021-Present", rating: "8.7", poster: "https://encrypted-tbn1.gstatic.com/images?q=tbn:ANd9GcRlh5rtk4GM_3RGhS2OEPEE470mV8QXa0eG-V2cKiacGoixPc3z", description: "Invincible is an animated superhero series about a teenager who inherits superpowers from his father, the world’s strongest hero. As he becomes a hero himself, he discovers dark truths about his father and the real cost of being a superhero, leading to intense battles and emotional conflicts." },
        ],
        korean: [
            { title: "Squid Game", year: "2021-Present", rating: "8.5", poster: "https://image.tmdb.org/t/p/w500/dDlEmu3EZ0Pgg93K2SVNLCjCSvE.jpg", description: "Hundreds of cash-strapped players accept a strange invitation to compete in children's games for a huge prize." },
            { title: "Kingdom", year: "2019-2021", rating: "8.4", poster: "https://m.media-amazon.com/images/M/MV5BY2FjMzE4MzktYzE5Zi00YzQ5LWI4ZTQtYzQ5ZTVlZDQ5YzJmXkEyXkFqcGdeQXVyMTEzMTI1Mjk3._V1_.jpg", description: "In a medieval Joseon, a mysterious plague turns people into flesh-eating zombies." }
        ],
        anime: [
            { title: "Attack on Titan", year: "2013-2023", rating: "9.1", poster: "https://encrypted-tbn2.gstatic.com/images?q=tbn:ANd9GcSvAzMxVb7pQUlHGjtC8do83vd-UClldQQivBaI3Dq1ny95Ewf4", description: "Humanity fights for survival against giant humanoid creatures called Titans." },
            { title: "Demon Slayer", year: "2019-Present", rating: "8.9", poster: "https://m.media-amazon.com/images/M/MV5BMWU1OGEwNmQtNGM3MS00YTYyLThmYmMtN2FjYzQzNzNmNTE0XkEyXkFqcGc@._V1_QL75_UX380_CR0,4,380,562_.jpg", description: "A young boy becomes a demon slayer after his family is slaughtered and his sister is turned into a demon." },
            { title: "death note", year: "2006-2007", rating: "9.0", poster: "https://m.media-amazon.com/images/M/MV5BMDU2MDcxODEtZjAwNS00OTg4LWIzMWQtYTRiZGMwNTM1ZTlkXkEyXkFqcGc@._V1_FMjpg_UY337_.jpg", description: "Death Note is a psychological thriller anime about a brilliant student who finds a notebook that can kill anyone whose name is written in it. He uses it to create his own idea of justice, leading to a deadly mind game with a mysterious detective trying to stop him." },
        ],
        movies: [
            { title: "Interstellar", year: "2014", rating: "8.6", poster: "https://m.media-amazon.com/images/M/MV5BZjdkOTU3MDktN2IxOS00OGEyLWFmMjktY2FiMmZkNWIyODZiXkEyXkFqcGdeQXVyMTMxODk2OTU@._V1_.jpg", description: "A team of explorers travel through a wormhole in space in an attempt to ensure humanity's survival." },
            { title: "Inception", year: "2010", rating: "8.8", poster: "https://m.media-amazon.com/images/M/MV5BMjAxMzY3NjcxNF5BMl5BanBnXkFtZTcwNTI5OTM0Mw@@._V1_.jpg", description: "A thief who steals corporate secrets through dream-sharing technology is given the inverse task of planting an idea." },
            { title: "The Dark Knight", year: "2008", rating: "9.0", poster: "https://m.media-amazon.com/images/M/MV5BMTMxNTMwODM0NF5BMl5BanBnXkFtZTcwODAyMTk2Mw@@._V1_.jpg", description: "Batman faces the Joker, a criminal mastermind who wants to create chaos in Gotham City." }
        ]
    };

    let currentFilter = "all";
    let currentSearch = "";

    function showToast(msg) {
        const toast = document.getElementById("toastMsg");
        toast.innerText = msg;
        toast.style.display = "block";
        setTimeout(() => toast.style.display = "none", 2000);
    }

    function performSearch() {
        const searchInput = document.getElementById("searchInput");
        currentSearch = searchInput.value.toLowerCase().trim();
        
        if (currentSearch === "") {
            showToast("Please enter a movie or TV show name");
            return;
        }
        
        renderAll();
        
        // Show search results count
        let totalResults = 0;
        for (let cat of ["world", "turkish", "korean", "anime", "movies"]) {
            let data = moviesDB[cat];
            if (data) {
                totalResults += data.filter(item =>
                    (currentFilter === "all" || currentFilter === cat) &&
                    item.title.toLowerCase().includes(currentSearch)
                ).length;
            }
        }
        
        if (totalResults > 0) {
            showToast(`Found ${totalResults} result(s) for "${searchInput.value}"`);
        } else {
            showToast(`No results found for "${searchInput.value}"`);
        }
    }

    function resetSearch() {
        currentSearch = "";
        document.getElementById("searchInput").value = "";
        currentFilter = "all";
        document.getElementById("categorySelect").value = "all";
        renderAll();
        showToast("Search reset - showing all content");
    }

    function renderAll() {
        const container = document.getElementById("allSectionsContainer");
        if (!container) return;
        
        let html = "";
        const categories = [
            { id: "world", title: "🌍 Top World TV Shows" },
            { id: "turkish", title: "🇹🇷 Turkish Series" },
            { id: "korean", title: "🇰🇷 Korean Dramas" },
            { id: "anime", title: "🇯🇵 Best Anime" },
            { id: "movies", title: "🎬 Top Rated Movies" }
        ];
        
        for (let cat of categories) {
            let data = moviesDB[cat.id];
            if (!data) continue;
            let filtered = data.filter(item =>
                (currentFilter === "all" || currentFilter === cat.id) &&
                (currentSearch === "" || item.title.toLowerCase().includes(currentSearch))
            );
            
            if (filtered.length > 0) {
                html +
