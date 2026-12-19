<template>
  <div>
    <div class="grid-container">

      <div class="header window" id="top">
        <div class="titlebar">
          <span>💻 ANIKA.EXE</span>
          <span class="t-btns"><span>_</span><span>□</span><span>×</span></span>
        </div>
        <img :src="folder + 'Graduation%20Picture.jpg'" alt="Picture of Anika Marie Silvestre" class="profile-pic">
        <h1>Hello, I’m Anika Marie Silvestre</h1>
        <p class="tagline">IT student. Curious learner. Future developer.</p>
        <p class="tagline">2nd Year BSIT Student | Asia Pacific College</p>
      </div>

      <div class="menu window">
        <div class="titlebar">
          <span>📁 Start Menu</span>
        </div>
        <ul>
          <li><a href="#about">About Me</a></li>
          <li><a href="#education">Education</a></li>
          <li><a href="#hobbies">Hobbies</a></li>
          <li><a href="#learning">What I'm Learning</a></li>
          <li><a href="#goals">Goals</a></li>
          <li><a href="#gallery">Gallery</a></li>
          <li><a href="#guestbook">Guestbook</a></li>
          <li><a href="#contact">Contact Me</a></li>
          <li><a href="#credits">Credits</a></li>
        </ul>
      </div>

      <div class="content window" id="about">
        <div class="titlebar">
          <span>📄 About Me.txt - Notepad</span>
          <span class="t-btns"><span>_</span><span>□</span><span>×</span></span>
        </div>
        <h1>About Me</h1>
        <p>Hi! I am a <b>2nd year BS Information Technology</b> student at <b>Asia Pacific College</b> (2025 - 2029).</p>
        <p>I enjoy learning about technology and exploring creative ideas. I believe that small steps lead to progress.</p>
        <p>I graduated from Manuel A. Roxas High School in 2024. In school I joined Girl Scouts and I was also a
          class officer and a muse.</p>

        <h2>My Basic Info</h2>
        <table class="info-table">
          <tr><th>Name</th><td>Anika Marie Silvestre</td></tr>
          <tr><th>Course</th><td>BS Information Technology</td></tr>
          <tr><th>Year Level</th><td>2nd Year</td></tr>
          <tr><th>School</th><td>Asia Pacific College</td></tr>
          <tr><th>High School</th><td>Manuel A. Roxas High School (2024)</td></tr>
          <tr><th>Roles</th><td>JPCS Operation Officer, SM Scholar</td></tr>
        </table>

        <h2 id="education">Education</h2>
        <table class="info-table">
          <tr>
            <th>School</th>
            <th>Level</th>
            <th>Achievements</th>
          </tr>
          <tr>
            <td>Trinidad Tecson ES</td>
            <td>Elementary</td>
            <td>YMCA Leader, Girl Scout, 3rd Place Poster Making Contest</td>
          </tr>
          <tr>
            <td>Manuel A. Roxas HS</td>
            <td>High School</td>
            <td>Girl Scout, YMCA Officer, Red Cross PIO, ICT Strand, Muse</td>
          </tr>
          <tr>
            <td>Asia Pacific College</td>
            <td>College (now)</td>
            <td>JPCS Operation Officer, IT Student, SM Scholar</td>
          </tr>
        </table>

        <h2 id="learning">What I'm Learning</h2>
        <ol>
          <li><b>HTML</b> - for the structure of my website</li>
          <li><b>CSS</b> - for the colors and design, with Flexbox and Grid so it fits phones, tablets and computers</li>
          <li><b>JavaScript</b> - for the button on this page</li>
          <li><b>Vue.js</b> - for my picture gallery and guestbook, made with a Vue component</li>
          <li><b>Bootstrap</b> - for the picture pop-up, the number badges and the guestbook form</li>
          <li><b>Git and GitHub</b> - for saving and hosting my website</li>
        </ol>

        <p id="demo">{{ demoMessage }}</p>
        <button type="button" @click="myFunction">Click Me</button>
      </div>

      <div class="facts window" id="hobbies">
        <div class="titlebar">
          <span>🎮 C:\Anika\Hobbies</span>
        </div>
        <h2>My Hobbies:</h2>
        <ul>
          <li>Badminton</li>
          <li>Playing Roblox</li>
          <li>Watching F1 Racing</li>
          <li>Playing Tekken</li>
          <li>Photography</li>
          <li>Drawing</li>
          <li>Playing Chess</li>
        </ul>
      </div>

      <div class="footer window" id="goals">
        <div class="titlebar">
          <span>📄 Goals.txt - Notepad</span>
          <span class="t-btns"><span>_</span><span>□</span><span>×</span></span>
        </div>
        <h2>My Goals In Life / Dreams</h2>
        <p>☐ To finish this course and to get a job.</p>
        <p>☐ To build useful websites and applications.</p>
        <p>☐ To have a successful life and support my family.</p>
        <p>☐ To get better at making websites every week.</p>
      </div>

    </div>

    <div>
      <main>

        <section id="music" class="window">
          <div class="titlebar">
            <span>🎵 Music Player</span>
            <span class="t-btns"><span>_</span><span>□</span><span>×</span></span>
          </div>
          <div class="player">
            <div class="record" :class="{ spinning: isPlaying }">
              <div class="record-center"></div>
            </div>
            <div class="player-info">
              <p class="now-playing">NOW PLAYING</p>
              <h2 class="song-artist">BTS</h2>
              <p class="song-title">Boy With Luv (feat. Halsey)</p>
              <div class="player-buttons">
                <button class="player-btn" @click="backSong" title="Back 10 seconds">⏮</button>
                <button class="player-btn play-btn" @click="playPause" :title="isPlaying ? 'Pause' : 'Play'">
                  {{ isPlaying ? "⏸" : "▶" }}
                </button>
                <button class="player-btn" @click="forwardSong" title="Forward 10 seconds">⏭</button>
              </div>
            </div>
          </div>
          <audio ref="song" @ended="songEnded" :src="songSrc"></audio>
        </section>

        <section id="gallery" class="window">
          <div class="titlebar">
            <span>🖼️ My Photos - Picture Gallery</span>
            <span class="t-btns"><span>_</span><span>□</span><span>×</span></span>
          </div>
          <h2>Picture Gallery</h2>

          <div class="filters">
            <button v-for="f in filters" :key="f.cat" type="button" class="filter"
              :class="{ active: f.cat === category }" @click="category = f.cat">
              {{ f.name }} <span class="badge rounded-pill bg-light text-dark">{{ countPhotos(f.cat) }}</span>
            </button>
          </div>

          <table class="gallery-table">
            <caption><b>My pictures</b></caption>
            <tbody>
              <tr v-for="(row, r) in rows" :key="r">
                <td class="photo" v-for="photo in row" :key="photo.file">
                  <a class="frame" :href="photoSrc(photo)" @click.prevent="openPhoto(photo)">
                    <img :src="photoSrc(photo)" :alt="photo.title" width="200" loading="lazy">
                    <span class="frame-title">{{ photo.title }}</span>
                  </a>
                </td>
                <td v-for="n in 4 - row.length" :key="'empty' + n"></td>
              </tr>
            </tbody>
          </table>

          <div class="modal fade show d-block" v-if="showModal" tabindex="-1" @click.self="closePhoto">
            <div class="modal-dialog modal-dialog-centered modal-lg">
              <div class="modal-content photo-modal">
                <div class="modal-header">
                  <h5 class="modal-title">{{ selected.title }}</h5>
                  <button type="button" class="btn-close btn-close-white" aria-label="Close" @click="closePhoto"></button>
                </div>
                <div class="modal-body text-center">
                  <img :src="photoSrc(selected)" :alt="selected.title" class="img-fluid rounded">
                </div>
                <div class="modal-footer">
                  <a class="btn btn-outline-secondary" :href="photoSrc(selected)" target="_blank" rel="noopener noreferrer">Open full size ↗</a>
                  <button type="button" class="btn btn-primary" @click="closePhoto">Close</button>
                </div>
              </div>
            </div>
          </div>
          <div class="modal-backdrop fade show" v-if="showModal"></div>
        </section>

        <section id="guestbook" class="window">
          <div class="titlebar">
            <span>📝 Guestbook.exe</span>
            <span class="t-btns"><span>_</span><span>□</span><span>×</span></span>
          </div>
          <h2>Guestbook</h2>
          <p class="center-text">Thank you for visiting! Please rate my website and leave a comment.</p>

          <div class="guestbook">
            <form class="guest-form" @submit.prevent="addComment">
              <label for="guestName" class="form-label">Your name</label>
              <input id="guestName" type="text" class="form-control" v-model="name" maxlength="40" placeholder="Example: Juan">

              <label for="guestRating" class="form-label">How do you like my website?</label>
              <select id="guestRating" class="form-select" v-model="rating">
                <option value="">Choose a rating</option>
                <option value="5">★★★★★ I love it!</option>
                <option value="4">★★★★☆ It's great</option>
                <option value="3">★★★☆☆ It's okay</option>
                <option value="2">★★☆☆☆ Needs work</option>
                <option value="1">★☆☆☆☆ I don't like it</option>
              </select>

              <label for="guestFavorite" class="form-label">Your favorite part (optional)</label>
              <select id="guestFavorite" class="form-select" v-model="favorite">
                <option value="">Choose a part</option>
                <option>About Me</option>
                <option>Hobbies</option>
                <option>Music Player</option>
                <option>Picture Gallery</option>
              </select>

              <label for="guestMessage" class="form-label">Your comment</label>
              <textarea id="guestMessage" class="form-control" rows="3" v-model="message" maxlength="300"
                placeholder="Write something nice :)"></textarea>

              <p class="text-danger" v-if="error">{{ error }}</p>
              <p class="text-success" v-if="thanks">{{ thanks }}</p>

              <button type="submit" class="btn95">✍ Sign Guestbook</button>
            </form>

            <div class="guest-list">
              <h3>Comments ({{ comments.length }})</h3>
              <p v-if="comments.length > 0">Average rating: <b>{{ averageRating }} / 5</b></p>
              <p v-else>No comments yet. Be the first to sign!</p>

              <div class="comment-card" v-for="(comment, i) in comments" :key="i">
                <p class="comment-top">
                  <b>{{ comment.name }}</b>
                  <span class="comment-stars">{{ stars(comment.rating) }}</span>
                </p>
                <p class="comment-text">{{ comment.message }}</p>
                <p class="comment-info">
                  {{ comment.date }}
                  <span v-if="comment.favorite"> | Favorite part: {{ comment.favorite }}</span>
                </p>
              </div>

              <button v-if="comments.length > 0" type="button" class="btn95" @click="clearComments">Clear comments</button>
            </div>
          </div>
        </section>

        <section id="contact" class="window">
          <div class="titlebar">
            <span>✉️ New Message</span>
            <span class="t-btns"><span>_</span><span>□</span><span>×</span></span>
          </div>
          <h2>Contact Me</h2>
          <p>You can see my projects on my GitHub:</p>
          <p><a class="btn95" href="https://github.com/APCamsilvestre140342" target="_blank"
              rel="noopener noreferrer">GitHub ↗</a></p>
        </section>

        <section id="credits" class="window">
          <div class="titlebar">
            <span>📚 Credits.txt - Notepad</span>
            <span class="t-btns"><span>_</span><span>□</span><span>×</span></span>
          </div>
          <h2>Credits / Resources</h2>
          <p>These are the resources I used to make my website (in alphabetical order):</p>
          <ul>
            <li><b>Bootstrap 5.3</b> - picture pop-up, number badges and form styles -
              <a href="https://getbootstrap.com/" target="_blank" rel="noopener noreferrer">getbootstrap.com</a></li>
            <li><b>BTS</b> - the song "Boy With Luv (feat. Halsey)" in my music player, from BIGHIT MUSIC</li>
            <li><b>Google Fonts</b> - the VT323 pixel font -
              <a href="https://fonts.google.com/specimen/VT323" target="_blank" rel="noopener noreferrer">fonts.google.com</a></li>
            <li><b>jsDelivr</b> - where Bootstrap and Vue.js are loaded from -
              <a href="https://www.jsdelivr.com/" target="_blank" rel="noopener noreferrer">jsdelivr.com</a></li>
            <li><b>MDN Web Docs</b> - guides for CSS Flexbox and CSS Grid -
              <a href="https://developer.mozilla.org/" target="_blank" rel="noopener noreferrer">developer.mozilla.org</a></li>
            <li><b>My own photos</b> - all the other pictures in my gallery</li>
            <li><b>The Manila Times</b> - the picture of me with my sister -
              <a href="https://www.manilatimes.net/2025/07/21/supplements/sm-foundation-college-scholarship-broadens-students-vision-for-the-future/2152767" target="_blank" rel="noopener noreferrer">manilatimes.net</a></li>
            <li><b>Vue.js 3</b> - the component of my picture gallery and guestbook -
              <a href="https://vuejs.org/" target="_blank" rel="noopener noreferrer">vuejs.org</a></li>
            <li><b>W3Schools</b> - HTML, CSS and responsive web design lessons -
              <a href="https://www.w3schools.com/" target="_blank" rel="noopener noreferrer">w3schools.com</a></li>
          </ul>
        </section>

      </main>
      <footer>
        <p>&copy; 2026 Anika Marie Silvestre. Made with curiosity and HTML. <a href="#top">Back to top ↑</a></p>
      </footer>
    </div>

    <div class="taskbar">
      <a href="#top" class="start-btn">🌸 Start</a>
      <span>ANIKA.EXE</span>
      <span class="clock">{{ clock }}</span>
    </div>
  </div>
</template>

<script>
const folder = "https://raw.githubusercontent.com/APCamsilvestre140342/APCamsilvestre140342-webprog-CS251_IT253-html-lessons/refs/heads/feature/4_AMS_customize_my_website/introduction/pictures/";

const photos = [
  { file: "Buwan ng Wika.jpg", title: "Buwan ng Wika Elementary", cat: "elem" },
  { file: "Secretary Elementary.jpg", title: "Secretary Elementary", cat: "elem" },
  { file: "Girl Scout Picture.jpg", title: "Girl Scout", cat: "elem" },
  { file: "Girl Scout With Uniform.jpg", title: "Girl Scout with Uniform", cat: "elem" },
  { file: "Elementary Muse.jpg", title: "Elementary Muse", cat: "elem" },
  { file: "Muse Kinder.jpg", title: "Muse Kinder", cat: "elem" },
  { file: "Officer Elementary.jpg", title: "Officer Elementary", cat: "elem" },
  { file: "YMCA Elementary.jpg", title: "YMCA Elementary", cat: "elem" },
  { file: "Muse Elementary.jpg", title: "Muse Elementary", cat: "elem" },
  { file: "Elementary UN Day.jpg", title: "Elementary UN Day", cat: "elem" },
  { file: "Ms. Earth High School.jpg", title: "Ms. Earth High School", cat: "hs" },
  { file: "With Asuka Sensei.jpg", title: "With Asuka Sensei", cat: "hs" },
  { file: "G10_AWARD.jpg", title: "Grade 10 Award", cat: "hs" },
  { file: "G10_Recognition.jpg", title: "Grade 10 Recognition", cat: "hs" },
  { file: "Award.jpg", title: "Award", cat: "hs" },
  { file: "Dancers.jpg", title: "Dancers", cat: "hs" },
  { file: "Poster Making.jpg", title: "Poster Making", cat: "hs" },
  { file: "slogan making contest .jpg", title: "Slogan Making Contest", cat: "hs" },
  { file: "Intrams.jpg", title: "Intrams", cat: "hs" },
  { file: "Ms. Malaysia Muse.jpg", title: "Ms. Malaysia Muse Senior High", cat: "shs" },
  { file: "Graduation Picture.jpg", title: "Senior High Graduation", cat: "shs" },
  { file: "RMMO Officer Snioer High.jpg", title: "RMMO Officer Senior High", cat: "shs" },
  { file: "UN Muse Senior High.jpg", title: "UN Muse Senior High", cat: "shs" },
  { file: "BONDING.jpg", title: "Bonding", cat: "shs" },
  { file: "ACQUITANCE PARTY.jpg", title: "Acquaintance Party", cat: "shs" },
  { file: "Graduation 2024.jpg", title: "Graduation 2024", cat: "shs" },
  { file: "RECOGNITION.jpg", title: "Recognition", cat: "shs" },
  { file: "SHS RECOGNITION.jpg", title: "Senior High Recognition", cat: "shs" },
  { file: "SHS_RECOGNITION.jpg", title: "Senior High Recognition Day", cat: "shs" },
  { file: "seniors gala night.jpg", title: "Seniors Gala Night", cat: "shs" },
  { file: "SENIORS_GALA NIGHT.jpg", title: "Seniors Gala Night with Friends", cat: "shs" },
  { file: "RED CROSS OFFICERS.jpg", title: "Red Cross Officers", cat: "shs" },
  { file: "SWIMMING WITH OUR TEACHER.jpg", title: "Swimming with Our Teacher", cat: "shs" },
  { file: "G11.jpg", title: "Grade 11", cat: "shs" },
  { file: "G11 (2).jpg", title: "Grade 11 Classmates", cat: "shs" },
  { file: "G11_Recognition.jpg", title: "Grade 11 Recognition", cat: "shs" },
  { file: "G12_Recognition Day .jpg", title: "Grade 12 Recognition Day", cat: "shs" },
  { file: "RMMO_Officers.jpg", title: "RMMO Officers", cat: "shs" },
  { file: "RMMO Officers.jpg", title: "RMMO Officers 2", cat: "shs" },
  { file: "RMMO_ Officers.jpg", title: "RMMO Officers 3", cat: "shs" },
  { file: "Red_Cross Officers.jpg", title: "Red Cross Officers 2", cat: "shs" },
  { file: "Red Cross Event.jpg", title: "Red Cross Event", cat: "shs" },
  { file: "FROSHNIGHT2025.jpg", title: "Frosh Night 2025", cat: "college" },
  { file: "FROSHNIGHT_2025.jpg", title: "Frosh Night 2025 with Friends", cat: "college" },
  { file: "PICTURE with Mr. Harley Sy.jpg", title: "With Mr. Harley Sy", cat: "college" },
  { file: "WITH MY PRETTY TEACHER.jpg", title: "With My Pretty Teacher", cat: "college" },
  { file: "WITH SCHOLAR FRIENDS.jpg", title: "With Scholar Friends", cat: "college" },
  { file: "SM Christmas Party.jpg", title: "SM Christmas Party", cat: "college" },
  { file: "ICT 201.jpg", title: "ICT 201", cat: "college" },
  { file: "With Fumiya and Friends.jpg", title: "With Fumiya and Friends", cat: "college" },
  { file: "With Fumiya_PBB HOUSEMATE.jpg", title: "With Fumiya - PBB Housemate", cat: "college" },
  { file: "https://manilatimes.net/manilatimes/uploads/images/2025/07/21/684848.jpg", title: "Me with My Sister", cat: "family" },
  { file: "JPCS Post About Me.jpg", title: "JPCS Post About Me", cat: "family" },
  { file: "FAMILY.jpg", title: "Family", cat: "family" },
  { file: "_FAMILY.jpg", title: "Family Picture", cat: "family" },
  { file: "WITH MY FRIENDS.jpg", title: "With My Friends", cat: "family" }
];

export default {
  name: "PersonalProfile",

  data() {
    return {
      folder: folder,
      demoMessage: "Click the button to see a message from me.",
      clock: "00:00",
      clockTimer: null,

      songSrc: "https://raw.githubusercontent.com/APCamsilvestre140342/APCamsilvestre140342-webprog-CS251_IT253-html-lessons/refs/heads/feature/4_AMS_customize_my_website/introduction/music/Boy%20With%20Luv%20-%20BTS%20(Ft.Halsey)%20Lyrics%20Video.mp3",
      isPlaying: false,

      photos: photos,
      category: "all",
      selected: photos[0],
      showModal: false,
      filters: [
        { name: "All", cat: "all" },
        { name: "Elementary", cat: "elem" },
        { name: "High School", cat: "hs" },
        { name: "Senior High", cat: "shs" },
        { name: "College", cat: "college" },
        { name: "Family", cat: "family" }
      ],

      name: "",
      rating: "",
      favorite: "",
      message: "",
      error: "",
      thanks: "",
      comments: []
    };
  },

  computed: {
    shownPhotos() {
      if (this.category === "all") {
        return this.photos;
      }
      return this.photos.filter(photo => photo.cat === this.category);
    },

    rows() {
      let rows = [];
      for (let i = 0; i < this.shownPhotos.length; i += 4) {
        rows.push(this.shownPhotos.slice(i, i + 4));
      }
      return rows;
    },

    averageRating() {
      let total = 0;
      for (let comment of this.comments) {
        total = total + comment.rating;
      }
      return (total / this.comments.length).toFixed(1);
    }
  },

  mounted() {
    let saved = localStorage.getItem("anikaGuestbook");
    if (saved) {
      this.comments = JSON.parse(saved);
    }

    this.showClock();
    this.clockTimer = setInterval(this.showClock, 1000);
  },

  unmounted() {
    clearInterval(this.clockTimer);
  },

  methods: {
    myFunction() {
      if (this.demoMessage === "Click the button to see a message from me.") {
        this.demoMessage = "Thank you for visiting my website! Have a nice day :)";
      } else {
        this.demoMessage = "Click the button to see a message from me.";
      }
    },

    showClock() {
      let now = new Date();
      let hours = now.getHours();
      let minutes = now.getMinutes();

      if (minutes < 10) {
        minutes = "0" + minutes;
      }

      this.clock = hours + ":" + minutes;
    },

    playPause() {
      let song = this.$refs.song;
      if (song.paused) {
        song.play();
        this.isPlaying = true;
      } else {
        song.pause();
        this.isPlaying = false;
      }
    },

    backSong() {
      this.$refs.song.currentTime -= 10;
    },

    forwardSong() {
      this.$refs.song.currentTime += 10;
    },

    songEnded() {
      this.isPlaying = false;
    },

    photoSrc(photo) {
      if (photo.file.startsWith("http")) {
        return photo.file;
      }
      return folder + encodeURI(photo.file);
    },

    countPhotos(cat) {
      if (cat === "all") {
        return this.photos.length;
      }
      return this.photos.filter(photo => photo.cat === cat).length;
    },

    openPhoto(photo) {
      this.selected = photo;
      this.showModal = true;
    },

    closePhoto() {
      this.showModal = false;
    },

    stars(number) {
      return "★".repeat(number) + "☆".repeat(5 - number);
    },

    addComment() {
      if (this.name.trim() === "" || this.rating === "" || this.message.trim() === "") {
        this.error = "Please fill in your name, your rating and your comment.";
        this.thanks = "";
        return;
      }

      this.comments.unshift({
        name: this.name.trim(),
        rating: Number(this.rating),
        favorite: this.favorite,
        message: this.message.trim(),
        date: new Date().toLocaleDateString()
      });

      localStorage.setItem("anikaGuestbook", JSON.stringify(this.comments));

      this.thanks = "Thank you for signing my guestbook, " + this.name.trim() + "!";
      this.error = "";

      this.name = "";
      this.rating = "";
      this.favorite = "";
      this.message = "";
    },

    clearComments() {
      this.comments = [];
      localStorage.removeItem("anikaGuestbook");
    }
  }
};
</script>

<style>
@import url("https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css");
@import url("https://fonts.googleapis.com/css2?family=VT323&display=swap");

* {
  box-sizing: border-box;
}

body {
  font-family: Tahoma, Verdana, sans-serif;
  font-size: 17px;
  line-height: normal;
  color: #000000;
  background-color: #1f8a8a;
  margin: 0;
  padding: 15px;
  padding-bottom: 60px;
}

h1, h2, h3, h4, h5, h6 {
  font-weight: bold;
  line-height: normal;
}

h1 {
  margin: 0.67em 0;
}

h2 {
  margin: 0.83em 0;
}

h1, h2 {
  font-family: "VT323", monospace;
}

p {
  margin: 1em 0;
}

ul, ol {
  margin: 1em 0;
  padding-left: 40px;
}

caption {
  caption-side: top;
  text-align: center;
  color: inherit;
  padding: 0;
}

button {
  font-family: Arial, sans-serif;
  line-height: normal;
}

img {
  vertical-align: baseline;
}

.grid-container {
  display: grid;
  grid-template-areas:
    'header'
    'menu'
    'main'
    'facts'
    'footer';
  background-color: transparent;
  gap: 15px;
}

@media (min-width: 600px) {
  .grid-container {
    grid-template-columns: 1fr 4fr;
    grid-template-areas:
      'header header'
      'menu   main'
      'facts  facts'
      'footer footer';
  }
}

@media (min-width: 768px) {
  .grid-container {
    grid-template-columns: 1fr 4fr 1fr;
    grid-template-areas:
      'header header header'
      'menu   main   facts'
      'footer footer footer';
  }
}

.window {
  background-color: #c3c3c3;
  color: #0a0a0a;
  border: 3px solid;
  border-color: #ffffff #808080 #808080 #ffffff;
  padding: 0 10px 10px 10px;
  box-shadow: 4px 4px 0 #0a0a0a;
}

.titlebar {
  background: linear-gradient(to right, #6a4fa8, #ec70aa);
  color: #ffffff;
  font-weight: bold;
  font-size: 14px;
  text-align: left;
  padding: 4px 6px;
  margin: 0 -10px 10px -10px;
  display: flex;
  justify-content: space-between;
}

.t-btns span {
  background-color: #c3c3c3;
  color: #0a0a0a;
  padding: 0 5px;
  margin-left: 3px;
  border: 1px solid #808080;
}

.btn95 {
  display: inline-block;
  background-color: #c3c3c3;
  border: 3px solid;
  border-color: #ffffff #0a0a0a #0a0a0a #ffffff;
  padding: 6px 15px;
  text-decoration: none;
}

.header {
  grid-area: header;
  background-color: #c3c3c3;
  text-align: center;
  color: #6a4fa8;
}

.header > h1 {
  font-size: 48px;
  margin: 10px 0;
}

.profile-pic {
  width: 150px;
  height: 150px;
  border: 5px solid #ec70aa;
  object-fit: cover;
  margin-top: 15px;
}

.tagline {
  font-style: italic;
  margin-top: 0;
  padding-bottom: 5px;
}

.menu {
  grid-area: menu;
}

.menu ul {
  list-style-type: none;
  margin: 0;
  padding: 0;
  display: flex;
  flex-wrap: wrap;
  gap: 7px;
}

.menu li {
  padding: 8px;
  background-color: #6a4fa8;
  color: #ffffff;
  border: 2px solid;
  border-color: #ffffff #0a0a0a #0a0a0a #ffffff;
  flex: 1 1 140px;
  margin-bottom: 0;
}

.menu li:hover {
  background-color: #ec70aa;
}

.menu a {
  color: #ffffff;
  text-decoration: none;
  display: block;
}

@media (min-width: 600px) {
  .menu ul {
    flex-direction: column;
  }

  .menu li {
    flex: none;
  }
}

.content {
  grid-area: main;
}

.content > h1 {
  font-size: 38px;
  margin-bottom: 7px;
  color: #6a4fa8;
}

.content > h2 {
  color: #6a4fa8;
  font-size: 28px;
}

.content > p {
  margin-bottom: 7px;
}

.content button {
  background-color: #c3c3c3;
  color: #0a0a0a;
  padding: 10px 20px;
  font-size: 16px;
  border-radius: 0;
  cursor: pointer;
  border: 3px solid;
  border-color: #ffffff #0a0a0a #0a0a0a #ffffff;
}

.content button:hover {
  background-color: #ffcd3c;
}

.info-table {
  border-collapse: collapse;
  width: 100%;
  background-color: #ffffff;
  margin-bottom: 10px;
}

.info-table th,
.info-table td {
  border: 1px solid #808080;
  padding: 8px;
  text-align: left;
}

.info-table th {
  background-color: #6a4fa8;
  color: #ffffff;
  width: 35%;
}

.facts {
  grid-area: facts;
  border: 3px solid;
  border-color: #ffffff #808080 #808080 #ffffff;
  background-color: #c3c3c3;
  padding: 10px;
}

.facts ul {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(150px, 1fr));
  gap: 5px 20px;
}

.facts li {
  margin-bottom: 0;
}

.facts > h2,
.footer > h2 {
  font-size: 26px;
}

.footer {
  grid-area: footer;
  background-color: #0099cc;
  color: #ffffff;
  text-align: center;
}

#music {
  margin-top: 15px;
}

.player {
  display: flex;
  align-items: center;
  gap: 40px;
  background-color: #1c1528;
  border-radius: 20px;
  padding: 30px 40px;
}

.record {
  width: 180px;
  height: 180px;
  border-radius: 50%;
  border: 6px solid #ec70aa;
  background: repeating-radial-gradient(#1a1a1a 0px, #1a1a1a 3px, #2a2a2a 4px, #1a1a1a 5px);
  display: flex;
  justify-content: center;
  align-items: center;
  flex-shrink: 0;
  animation: spin 4s linear infinite;
  animation-play-state: paused;
}

.record.spinning {
  animation-play-state: running;
}

.record-center {
  width: 30px;
  height: 30px;
  border-radius: 50%;
  background-color: #ffcd3c;
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.now-playing {
  color: #b9a8d8;
  letter-spacing: 3px;
  margin: 0;
}

#music .song-artist {
  font-family: "VT323", monospace;
  color: #ffffff;
  font-size: 64px;
  margin: 0;
  line-height: 1;
}

.song-title {
  color: #ec70aa;
  margin: 5px 0 15px 0;
}

.player-btn {
  width: 55px;
  height: 55px;
  border-radius: 50%;
  border: none;
  background-color: #33284a;
  color: #ffffff;
  font-size: 18px;
  margin-right: 10px;
  cursor: pointer;
}

.player-btn:hover {
  background-color: #4a3a6a;
}

.play-btn {
  background-color: #ec70aa;
}

.play-btn:hover {
  background-color: #f08fbd;
}

@media (max-width: 600px) {
  .player {
    flex-direction: column;
    text-align: center;
    gap: 20px;
  }
}

#gallery,
#contact {
  background-color: #c3c3c3;
  margin-top: 15px;
}

#gallery h2,
#contact h2 {
  color: #6a4fa8;
  font-size: 30px;
  text-align: center;
}

#gallery img {
  max-width: 100%;
  height: auto;
}

#gallery table {
  width: 100%;
  border: 1px outset;
  border-collapse: separate;
  table-layout: fixed;
}

#gallery td {
  border: 1px inset;
  padding: 8px;
  text-align: center;
  vertical-align: top;
}

.filters {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 10px;
  margin-bottom: 15px;
}

.filter {
  border: 2px solid #6a4fa8;
  background-color: transparent;
  color: #0a0a0a;
  border-radius: 20px;
  padding: 6px 16px;
  margin: 0;
  font-family: "VT323", monospace;
  font-size: 22px;
  font-weight: normal;
  cursor: pointer;
}

.filter.active,
.filter:hover {
  background-color: #6a4fa8;
  color: #ffffff;
}

.filter .badge {
  font-family: Tahoma, Verdana, sans-serif;
  font-size: 12px;
  vertical-align: middle;
}

.frame {
  display: block;
  max-width: 245px;
  margin: 0 auto;
  position: relative;
  overflow: hidden;
  border-radius: 15px;
  box-shadow: 0 5px 15px rgba(0, 0, 0, 0.25);
  transition: transform 0.3s, box-shadow 0.3s;
}

#gallery .frame img {
  display: block;
  width: 100%;
  height: 260px;
  object-fit: cover;
  transition: transform 0.4s;
}

.frame-title {
  position: absolute;
  bottom: 0;
  left: 0;
  width: 100%;
  padding: 10px;
  color: #ffffff;
  font-family: "VT323", monospace;
  font-size: 22px;
  font-weight: normal;
  text-align: left;
  background: linear-gradient(transparent, rgba(106, 79, 168, 0.9));
}

.frame:hover {
  transform: translateY(-5px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.35);
}

#gallery .frame:hover img {
  transform: scale(1.05);
}

@media (max-width: 600px) {
  #gallery tr {
    display: flex;
    flex-wrap: wrap;
  }

  #gallery td {
    width: 50%;
  }

  #gallery .frame img {
    height: 180px;
  }

  .frame-title {
    font-size: 18px;
  }
}

.photo-modal .modal-header {
  background: linear-gradient(to right, #6a4fa8, #ec70aa);
  color: #ffffff;
}

.photo-modal .modal-title {
  font-family: "VT323", monospace;
  font-size: 28px;
}

.photo-modal .modal-body img {
  max-height: 70vh;
}

.photo-modal .btn-primary {
  background-color: #6a4fa8;
  border-color: transparent;
}

.photo-modal .btn-primary:hover {
  background-color: #ec70aa;
  border-color: transparent;
}

#guestbook {
  margin-top: 15px;
}

#guestbook h2,
#credits h2 {
  color: #6a4fa8;
  font-size: 30px;
  text-align: center;
}

.center-text {
  text-align: center;
}

.guestbook {
  display: grid;
  grid-template-columns: 1fr;
  gap: 20px;
}

@media (min-width: 768px) {
  .guestbook {
    grid-template-columns: 1fr 1fr;
  }
}

.guest-form,
.guest-list {
  background: linear-gradient(to right, #6a4fa8, #ec70aa);
  color: #ffffff;
  border: 2px solid;
  border-color: #808080 #ffffff #ffffff #808080;
  padding: 15px;
}

.guest-form .form-label {
  font-weight: bold;
  margin-top: 10px;
}

.guest-form .form-control,
.guest-form .form-select {
  border-color: #b9a8d8;
}

.guest-form .btn95 {
  margin-top: 10px;
  cursor: pointer;
}

.guest-form .text-danger {
  color: #ffcd3c !important;
  font-weight: bold;
}

.guest-form .text-success {
  color: #ffffff !important;
  font-weight: bold;
}

.guest-list h3 {
  font-family: "VT323", monospace;
  color: #ffffff;
  font-size: 26px;
  margin-top: 0;
}

.comment-card {
  border-left: 5px solid #ec70aa;
  background-color: #f6f1fc;
  color: #0a0a0a;
  padding: 8px 12px;
  margin-bottom: 10px;
}

.comment-top {
  display: flex;
  justify-content: space-between;
  margin: 0;
}

.comment-stars {
  color: #ec70aa;
}

.comment-text {
  margin: 5px 0;
}

.comment-info {
  font-size: 13px;
  color: #555555;
  margin: 0;
}

#contact {
  text-align: center;
}

#contact a {
  color: purple;
  font-weight: bold;
}

#credits {
  margin-top: 15px;
}

#credits a:link {
  color: #6a4fa8;
}

#credits a:visited {
  color: #8e5cc4;
}

#credits a:hover {
  color: #ec70aa;
}

#credits a:active {
  color: #d63384;
}

footer {
  background-color: #6a4fa8;
  color: #0a0a0a;
  text-align: center;
  padding: 10px;
  margin-top: 15px;
}

footer a {
  color: #ffffff;
}

.taskbar {
  position: fixed;
  bottom: 0;
  left: 0;
  width: 100%;
  background-color: #c3c3c3;
  border-top: 3px solid #ffffff;
  padding: 6px 10px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.start-btn {
  font-weight: bold;
  color: #0a0a0a;
  text-decoration: none;
  background-color: #c3c3c3;
  border: 3px solid;
  border-color: #ffffff #0a0a0a #0a0a0a #ffffff;
  padding: 3px 12px;
}

.clock {
  border: 2px solid;
  border-color: #808080 #ffffff #ffffff #808080;
  padding: 3px 10px;
}
</style>