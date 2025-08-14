<script lang="ts">
  const clientId = import.meta.env.VITE_PUBLIC_CLIENT_ID;
  import { onMount } from "svelte";
  const playingData = $state({
    currentSong: null as {
      name: string;
      artists: { name: string }[];
      image: string;
      album: { name: string; images: { url: string }[] };
      uri: string;
    } | null,
  });
  // Function to redirect to Spotify's authorization code flow
  onMount(async () => {
    const params = new URLSearchParams(window.location.search);
    const code = params.get("code");
    console.log("Code from URL:", code);
    if (code) {
      const urlParams = new URLSearchParams(window.location.search);
      const code = urlParams.get("code");
      console.log("Code from URL:", code);
      if (code) {
        const token = await getAccessToken(code);
        console.log("Access Token:", token);
        localStorage.setItem("access_token", token);
        // clear code from URL
        window.history.replaceState(
          {},
          document.title,
          window.location.pathname
        );
      } else {
        console.error("Missing code or verifier in local storage.");
      }
    }
  });

  async function redirectToAuthCodeFlow() {
    const verifier = generateCodeVerifier(128);
    const challenge = await generateCodeChallenge(verifier);
    console.log("Code Verifier:", verifier);
    localStorage.setItem("verifier", verifier);

    const params = new URLSearchParams();
    params.append("client_id", clientId);
    params.append("response_type", "code");
    params.append("redirect_uri", "http://localhost:5173");
    params.append(
      "scope",
      "user-read-playback-state user-read-currently-playing"
    );
    params.append("code_challenge_method", "S256");
    params.append("code_challenge", challenge);

    const authUrl = `https://accounts.spotify.com/authorize?${params.toString()}`;
    window.location.href = authUrl;
  }

  async function getAccessToken(code: string) {
    const verifier = localStorage.getItem("verifier");

    const params = new URLSearchParams();
    params.append("client_id", clientId);
    params.append("grant_type", "authorization_code");
    params.append("code", code);

    params.append("redirect_uri", "http://localhost:5173");
    params.append("code_verifier", verifier!);

    const result = await fetch("https://accounts.spotify.com/api/token", {
      method: "POST",
      headers: { "Content-Type": "application/x-www-form-urlencoded" },
      body: params,
    });

    const { access_token } = await result.json();
    return access_token;
  }

  function generateCodeVerifier(length: number) {
    let text = "";
    let possible =
      "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789";

    for (let i = 0; i < length; i++) {
      text += possible.charAt(Math.floor(Math.random() * possible.length));
    }
    return text;
  }

  async function generateCodeChallenge(codeVerifier: string) {
    const data = new TextEncoder().encode(codeVerifier);
    const digest = await window.crypto.subtle.digest("SHA-256", data);
    return btoa(String.fromCharCode.apply(null, [...new Uint8Array(digest)]))
      .replace(/\+/g, "-")
      .replace(/\//g, "_")
      .replace(/=+$/, "");
  }

  async function getCurrentPlayingSong() {
    const token = localStorage.getItem("access_token");
    if (!token) {
      console.error("No access token found.");
      return;
    }

    const response = await fetch("https://api.spotify.com/v1/me/player", {
      headers: {
        Authorization: `Bearer ${token}`,
      },
    });

    if (!response.ok) {
      console.error(
        "Failed to fetch current playing song:",
        response.statusText
      );
      return;
    }

    const data = await response.json();
    console.log("Current Playing Song:", data);
    if (data && data.item) {
      playingData.currentSong = {
        name: data.item.name,
        artists: data.item.artists,
        image: data.item.album.images[0]?.url || "",
        album: {
          name: data.item.album.name,
          images: data.item.album.images,
        },
        uri: data.item.uri,
      };
    } else {
      playingData.currentSong = null;
    }
  }

  // use color thief to get the dominant color of the album cover and set the background color with a blurred effect
  import ColorThief from "colorthief";
  const colorThief = new ColorThief();
  let bgColor: any;
  onMount(() => {
    const img = document.querySelector("img");
    if (img) {
      img.addEventListener("load", () => {
        const dominantColor = colorThief.getColor(img);
        const backgroundColor = `rgba(${dominantColor[0]}, ${
          dominantColor[1]
        }, ${dominantColor[2]}, 1)`;
        bgColor = backgroundColor;
        document.body.style.backgroundColor = backgroundColor;
        // document.body.style.filter = "blur(10px)";
      });
    }
    //update current-song div background color
    const currentSongDiv = document.getElementById("current-song");
    if (currentSongDiv) {
      currentSongDiv.style.backgroundColor = bgColor;
      currentSongDiv.style.backdropFilter = "blur(1px)";
      currentSongDiv.style.borderRadius = "10px";
      currentSongDiv.style.padding = "20px";
    }
  });
</script>

<main class="bg-stone-900 min-h-screen">
  <div class="container mx-auto p-4">
    <button
      class="mt-4 px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600"
      onclick={getCurrentPlayingSong}
    >
      Get Current Playing Song
    </button>
    <button
      class="mt-4 px-4 py-2 bg-green-500 text-white rounded hover:bg-green-600"
      onclick={() => redirectToAuthCodeFlow()}
    >
      Login with Spotify
    </button>
  </div>
  <div class="container mx-auto p-4 relative" id="current-song">
    {#if playingData.currentSong}
      <div class="absolute inset-0 z-0 overflow-hidden rounded-lg">
        <img
          src={playingData.currentSong.image}
          alt="Blurred Album Art Background"
          class="w-full h-full object-cover blur-xl scale-100 opacity-60"
          style="position:absolute;top:0;left:0;width:100%;height:100%;pointer-events:none;"
        />
      </div>
      <div
        class="relative z-10 mt-4 mx-auto p-4 rounded shadow backdrop-blur-lg flex flex-col items-center"
        style="max-width: 350px;"
      >
        <h2 class="text-xl font-semibold mb-2 text-center">
          Currently Playing
        </h2>
        <p class="text-gray-900 text-center">
          {playingData.currentSong?.name} by
          {#if playingData.currentSong}
            {#each playingData.currentSong.artists as artist, i}
              {artist.name}{i < playingData.currentSong.artists.length - 1
                ? ", "
                : ""}
            {/each}
          {/if}
        </p>
        <div class="mt-2 flex justify-center">
          <img
            src={playingData.currentSong.image}
            alt="Album Cover"
            class="w-32 h-32 rounded"
          />
        </div>
        <p class="mt-2 text-gray-500 text-center">
          Album: {playingData.currentSong.album.name}
        </p>
        <a
          href={playingData.currentSong.uri}
          target="_blank"
          rel="noopener noreferrer"
          class="mt-2 inline-block px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600"
          >Listen on Spotify</a
        >
      </div>
    {:else}
      <p class="mt-4 text-gray-600">No song is currently playing.</p>
    {/if}
  </div>
</main>
