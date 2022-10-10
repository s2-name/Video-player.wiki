# Get started
## Download & integration
To start integrating the module, download the file `video-player.js` and the `sources\` folder and move them to your project folder.
Add the line `<script src="url/to/video-player.js"></script>` to the `<head>` block of the page where you plan to integrate the video player.
## HTML structure
Create the following HTML structure:
```
<div class="video_wrapper">
	<video src="https://url.com/url" id="video"></video>
	<div class="player_controls">
		<span class="player_play_pause">
			<img src="sources/player_icons/pause.svg" alt="play">
		</span>
		<span class="player_mute"><img src="sources/player_icons/volume_on.svg" alt="volume on"></span>
		<div class="player_volume">
			<div class="player_volume_track"></div>
			<div class="player_volume_slider"></div>
		</div>
		<span class="player_current_time">00:00</span>
		<div class="player_tracks">
			<div class="player_track_full"></div>
			<div class="player_track_current"></div>
		</div>
		<span class="player_full_time">00:00</span>
		<span class="player_fullscreen"><img src="sources/player_icons/fullscreen.svg" alt="fullscreen"></span>
	</div>
</div>
```
You can change the class names and the order of the elements in the controls block. You can also change the images in the "sources/player_icons/" folder. If you change the names of classes or images, you will need to change the links to them in the HTML structure and in the player object, more details below.
To create a structure using the Emmet plugin, use this construction:
```
.video_wrapper>video#video+.player_controls>(span.player_play_pause>img[src="sources/player_icons/pause.svg" alt="play"])+(span.player_mute>img[src="sources/player_icons/volume_on.svg" alt="volume on"])+(.player_volume>.player_volume_track+.player_volume_slider)+span.player_current_time+(.player_tracks>.player_track_full+.player_track_current)+span.player_full_time+span.player_fullscreen>img[src="sources/player_icons/fullscreen.svg" alt="fullscreen"]
```
## CSS
Add the following mandatory styles to your main css file (class names can be changed):
```
.video_wrapper{
	position: relative;
	z-index: 2147483647 !important;
}
.player_controls img{
	width: 25px;
	display: block;
}
.player_volume{
	width: 70px;
	height: 20px;
	display: flex;
	align-items: center;
	position: relative;
}
.player_volume_track{
	width: 60px;
	height: 10px;
}
.player_volume_slider{
	width: 10px;
	height: 20px;
	position: absolute;
	left: 10%;
	transform: translateX(-50%);
	pointer-events: none;
}
.player_tracks{
	width: 100%;
	height: 10px;
	position: relative;
}
.player_track_full{
	height: 100%;
	position: absolute;
	top: 0;
	left: 0;
	bottom: 0;
	width: 100%;
	z-index: 19;
}
.player_track_current{
	height: 100%;
	position: absolute;
	top: 0;
	left: 0;
	bottom: 0;
	z-index: 20;
	pointer-events: none;
}
```
## JavaScript
In your main JavaScript file, add approximately the following code:
```
window.onload = ()=>{
	let controls = {
		"wrapper": ".player_controls",    // .class | #id | tag
		"play_pause": ".player_play_pause",
		"mute": ".player_mute",
		"volume": ".player_volume",
		"volume_track": ".player_volume_track",
		"volume_slider": ".player_volume_slider",
		"current_time": ".player_current_time",
		"full_time": ".player_full_time",
		"tracks_wrapp": ".player_tracks",
		"tracks_full": ".player_track_full",
		"tracks_curr": ".player_track_current",
		"fullscreen": ".player_fullscreen"
	};
	let wrapper = document.querySelector(".video_wrapper");
	let video = document.getElementById("video");
	let player = new Player(video, wrapper, controls)
};
```
If you have changed the class names before, then change them here.
If you have changed the names and/or paths to the images, then change them here using this function:
```
player.icons = {
	"play": "new/path/to/play.svg",
	"pause": "new/path/to/pause.svg",
	"volume_on": "new/path/to/volume_on.svg",
	"volume_off": "new/path/to/volume_off.svg",
	"fullscreen": "new/path/to/fullscreen.svg",
	"exit_fullscreen": "new/path/to/exit_fullscreen.svg",
};
```
You can use images in .png format.
[Instructions](https://github.com/s2-name/Video-player/wiki/How-to-change-the-color-of-SVG) on how to change the color of an SVG image.