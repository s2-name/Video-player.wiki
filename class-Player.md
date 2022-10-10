# Class Player
## JS code:
```
let log = console.log;

// let controls = {
// 	"wrapper": ".player_controls",    // .class | #id | tag
// 	"play_pause": ".player_play_pause",
// 	"mute": ".player_mute",
// 	"volume": ".player_volume",
// 	"volume_track": "player_volume_track",
// 	"volume_slider": "player_volume_slider",
// 	"current_time": ".player_current_time",
// 	"full_time": ".player_full_time",
// 	"tracks_wrapp": ".player_tracks",
// 	"tracks_full": ".player_track_full",
// 	"tracks_curr": ".player_track_current",
// 	"fullscreen": ".player_fullscreen"
// };



class Player{
	constructor(video_obj, wrapper, controls){
		this.video = video_obj;
		this.wrapper = wrapper;
		this.controls_wrapper = document.querySelector(controls['wrapper']);
		this.play_pause = document.querySelector(controls['play_pause']);
		this.mute = document.querySelector(controls['mute']);
		this.volume = document.querySelector(controls['volume']);
		this.volume_track = document.querySelector(controls['volume_track']);
		this.volume_slider = document.querySelector(controls['volume_slider']);
		this.current_time = document.querySelector(controls['current_time']);
		this.full_time = document.querySelector(controls['full_time']);
		this.tracks_wrapp = document.querySelector(controls['tracks_wrapp']);
		this.tracks_full = document.querySelector(controls['tracks_full']);
		this.tracks_curr = document.querySelector(controls['tracks_curr']);
		this.fullscreen = document.querySelector(controls['fullscreen']);
		// this. = document.querySelector(controls['']);

		this.play_pause.addEventListener("click", this.toggle_play_pause.bind(this));
		this.mute.addEventListener("click", this.toggle_mute.bind(this));
		this.fullscreen.addEventListener("click", this.toggle_fullscreen.bind(this));
		this.tracks_full.addEventListener("click", this.__set_time.bind(this));
		this.video.addEventListener("timeupdate", this.update_time.bind(this));
		this.video.addEventListener("mousemove", this.__show_controls.bind(this));
		this.video.addEventListener("canplaythrough", this.set_full_time.bind(this));
		this.video.addEventListener("click", this.toggle_play_pause.bind(this));
		this.video.addEventListener("dblclick", this.__rewind.bind(this));
		this.volume_track.addEventListener("click", this.__set_volume.bind(this));
		this.volume.addEventListener("mousemove", this.__move_volume_slider.bind(this));
		document.addEventListener("keyup", this.__keyhendler.bind(this));

		this.__video_duration = 0;
		this.__timeoutID;

		this.hide_controls_timeout = 5000;
		this.rewind_value = 5;
		this.volume_value = 0.1;

		this.icons = {
			"play": "sources/player_icons/play.svg",
			"pause": "sources/player_icons/pause.svg",
			"volume_on": "sources/player_icons/volume_on.svg",
			"volume_off": "sources/player_icons/volume_off.svg",
			"fullscreen": "sources/player_icons/fullscreen.svg",
			"exit_fullscreen": "sources/player_icons/exit_fullscreen.svg",
		};

	}


	toggle_play_pause() {
		let is_paused = this.video.paused;

		if(is_paused){
			this.video.play();
			this.play_pause.querySelector("img").src = this.icons['play'];
			this.__timeoutID = setTimeout(this.__hide_controls.bind(this), this.hide_controls_timeout);
		}else{
			this.video.pause();
			this.play_pause.querySelector("img").src = this.icons['pause'];
		}
	}


	toggle_mute() {
		let is_mute = this.video.muted;
		if(is_mute){
			this.video.muted = false;
			this.mute.querySelector("img").src = this.icons['volume_on'];
		}else{
			this.video.muted = true;
			this.mute.querySelector("img").src = this.icons['volume_off'];
		}
	}


	toggle_fullscreen() {
		let isInFullScreen = (document.fullscreenElement && document.fullscreenElement !== null) ||
	        (document.webkitFullscreenElement && document.webkitFullscreenElement !== null) ||
	        (document.mozFullScreenElement && document.mozFullScreenElement !== null) ||
	        (document.msFullscreenElement && document.msFullscreenElement !== null);

		if(isInFullScreen){
			if (document.exitFullscreen) {
	            document.exitFullscreen();
	        } else if (document.webkitExitFullscreen) {
	            document.webkitExitFullscreen();
	        } else if (document.mozCancelFullScreen) {
	            document.mozCancelFullScreen();
	        } else if (document.msExitFullscreen) {
	            document.msExitFullscreen();
	        }

			this.video.classList.remove("fullscreen");
			this.fullscreen.querySelector('img').src = this.icons['fullscreen'];
		}else{
			if (this.wrapper.requestFullscreen) {
			    this.wrapper.requestFullscreen();
			} else if (this.wrapper.webkitRequestFullscreen) { /* Safari */
			    this.wrapper.webkitRequestFullscreen();
			} else if (this.wrapper.msRequestFullscreen) { /* IE11 */
			    this.wrapper.msRequestFullscreen();
			}
			this.video.classList.add("fullscreen");
			this.fullscreen.querySelector('img').src = this.icons['exit_fullscreen'];
		}
	}


	__set_time(e) {
		let x = e.layerX;
		let width = e.target.clientWidth;
		let percent = x/width;
		this.video.currentTime = this.video.duration*percent;
	}


	update_time() {
		let cur_time_pos = this.video.currentTime;
		this.current_time.innerHTML = this.__format_time(cur_time_pos);
		let percent = cur_time_pos/this.__video_duration*100;
		this.tracks_curr.style = "width:"+percent+"%;";
	}


	set_full_time() {
		this.__video_duration = this.video.duration;
		this.full_time.innerHTML = this.__format_time(this.__video_duration);

		let vol = localStorage.getItem("player_volume");
		if(!vol){
			vol = this.video.volume;
		}
		this.video.volume = vol;
		this.volume_slider.style = "left:"+vol*100+"%;";
	}


	__rewind(e){
		let x = e.layerX;
		let middle = e.target.clientWidth/2;
		if(x>middle){
			this.rewind(1);
		}else{
			this.rewind(0);
		}
	}


	rewind(d){
		if(d){
			this.video.currentTime = this.video.currentTime+this.rewind_value;
		}else{
			this.video.currentTime = this.video.currentTime-this.rewind_value;
		}
	}


	__set_volume(e){
		let x = e.layerX;
		let width = e.target.clientWidth;
		let percent = x/width;
		this.set_volume(percent);
	}


	set_volume(percent){
		if(percent>0 && percent<1){
			this.video.volume = percent;
			this.volume_slider.style = "left:"+percent*100+"%;";
			localStorage.setItem("player_volume", percent);
		}
	}


	__move_volume_slider(e){
		if(e.buttons == 1){
			let percent = e.movementX/e.target.clientWidth;
			this.set_volume(this.video.volume+percent);
		}
	}


	__keyhendler(e){
		let code = e.keyCode;
		switch (code) {
			case 32:             // Space
				this.toggle_play_pause();
				break;
			case 39:             // ->
				this.rewind(1);
				break;
			case 37:             //<-
				this.rewind(0);
				break;
			case 38:             // arrowUp
				this.set_volume(this.video.volume + this.volume_value);
				break;
			case 40:             // arrowDown
				this.set_volume(this.video.volume - this.volume_value);
				break;
			case 70:             // f (fullscreen)
				this.toggle_fullscreen();
				break;
			case 77:            // m (mute)
				this.toggle_mute();
				break;
		}
	}


	set_src(src){
		this.video.src = src;
	}


	play(){
		this.video.play();
	}


	pause(){
		this.video.pause();
	}


	__format_time(time) {
		let h = Math.floor(time / 3600);
	    let m = this.__add_zero(Math.floor(time % 3600 / 60));
	    let s = this.__add_zero(Math.floor(time % 3600 % 60));
	    let hours = "";
		
		if(h>0){
			let hours = this.__add_zero(h)+":";
		}
		return hours+m+":"+s;
	}


	__add_zero(num) {
		if(num<10){
			return "0"+num;
		}else{
			return num;
		}
	}


	__hide_controls() {
		this.controls_wrapper.classList.add("hide");
	}


	__show_controls() {
		this.controls_wrapper.classList.remove("hide");
		clearTimeout(this.__timeoutID);
		this.__timeoutID = setTimeout(this.__hide_controls.bind(this), this.hide_controls_timeout);
	}
}
```
## Atributs
1. `this.video` - A reference to the HTML video object. All [methods and attributes](https://www.w3schools.com/tags/ref_av_dom.asp) belonging to video are available. Each time the current time is updated, the this.update_time method is called. When the "mousemove" event (moving the cursor over the object), the this.__show_controls method is called.  When the "canplaythrough" event occurs (metadata has loaded and the video can be started), the this.set_full_time method is called, which sets the total duration of the video and its volume. When clicked, the this.toggle_play_pause method is called. When double-clicking, the this.__rewind method is called, which determines the area where the click occurred and, depending on this, rewinds the video to the positive or negative side.
2. `this.wrapper` - A reference to the wrapper object. This object switches to full-screen mode.
3. `this.controls_wrapper` - A reference to the control element wrapper object. This object gets the "hide" class when idle for more than n-milliseconds specified in this.hide_controls_timeout.
4. `this.play_pause` - A reference to the object of the play-pause button. When clicked, it calls the this.toggle_play_pause method.
5. `this.mute` - A reference to the mute button object. When clicked, it calls the this.toggle_mute method.
6. `this.volume` - A reference to the volume control wrapper object. It is used to track the movement of the cursor with the mouse button held down (to change the volume).
7. `this.volume_track` - A reference to the volume control track object. Used for click tracking.
8. `this.volume_slider` - A reference to the pointer object. Used only for visualization purposes.
9. `this.current_time` - A reference to an object containing the current time of the video clip. Stores the current time.
10. `this.full_time` - A reference to an object containing the total time of the video clip. Stores the duration of the video.
11. `this.tracks_wrapp` - A reference to a wrapper object for tracks of duration.
12. `this.tracks_full` - A reference to a track object of total duration.  When clicked, it calls the this.set_time method, which changes the current time.
13. `this.tracks_curr` - A reference to the track object of the current time.  Used only for visualization.
14. `this.fullscreen` - A reference to the object of the button for switching full-screen mode. When clicked, it calls the this.toggle_fullscreen method.
15. `this.hide_controls_timeout` - Contains the time (in milliseconds) after which this.controls_wrapper will receive the "hide" class. 1 second is equal to 1000 milliseconds.
16. `this.rewind_value` - Contains the time (in seconds) for which the video is being rewound.
17. `this.volume_value` - Contains the value by which the volume will be changed using the keys (0.1 - 10%). Acceptable values t 0 to 1
18. `this.icons` - An associative array that contains image paths for interface icons.
## Methods
1. `toggle_play_pause()` - Toggles the video state.  If the video is playing, then it is paused and the icon changes to the play state, otherwise the video starts and the icon changes to the pause state.
2. `toggle_mute()` - Enables/disables mute on video.
3. `toggle_fullscreen()` - Puts this.wrapper in fullscreen mode or outputs all elements from fullscreen mode. Changes the icon of this.fullscreen.  When converting a video to fullscreen mode, it gets the `fullscreen` class.
4. `update_time()` - Called when the current time changes (several times per second). Changes the time in this.current_time, changes the style of this.tracks_curr (changes the width).
5. `set_full_time()` - Called when the metadata of the video is loaded and it is ready to play. Changes the value of this.full_time (total duration) and this.volume_slider.style (moves the slider volume control according to the current video volume).
6. `rewind(d)` - Rewinds the video to the value of this.rewind_value in the positive or negative direction. Takes a logical value (0 or 1) - the direction of rewinding.  1 - plus, 0 - minus.
7. `set_volume(persent)` - Changes the volume. Takes a decimal value (0-1).  Changes the volume of the video, changes the style of the volume control, writes the value of `player_volume` to localStorage (so that the next time the page with this player loads, the volume remains at the same level).
8. `set_src(src)` - Modifies the current video file. Accepts the URL of the new file.
9. `play()` - Starts the video.
10. `pause()` - Pauses the video.
## Private attributes
1. `this.__video_duration` - Stores the total duration of the video in seconds.
2. `this.__timeoutID` - Stores the id of the timeout function for hiding controls.
## Private methods
1. `__set_time(e)` - Called when the duration track is clicked. Calculates the position of the click and changes the current time of the video.
2. `__rewind(e)` - Called when the video is double-clicked. Determines the position of the click and if it was to the right of the middle of the object, the method this.rewind(1); is called, i.e. fast forward, otherwise this.rewind(0); - backward.
3. `__set_volume(e)` - It is called when you click on the volume control track and changes the volume of the video. Determines the position of the click, the percentage relative to the width of the object and calls the method this.set_volume(percentage); (set the volume to "percent").
4. `__move_volume_slider(e)` - Called when moving the mouse cursor over the this.volume object. If the left mouse button was pressed when moving, then a percentage is calculated relative to the movement and width of the object, then this percentage is passed to the this.set_volume method.
5. `__keyhendler(e)` - Called when a key is pressed on the keyboard. Determines the code of the pressed key and, in accordance with the code, calls the corresponding method:
* 32 - space - this.toggle_play_pause()
* 39 - arrow right - this.rewind(1) - fast forward
* 37 - arrow left - this.rewind(0)- rewind
* 38 - arrow up - this.set_volume(this.video.volume + this.volume_value)
* 40 - arrow down - this.set_volume(this.video.volume - this.volume_value)
* 70 - f - this.toggle_fullscreen()
* 77 - m - this.toggle_mute()
6. `__format_time(time)` - Takes seconds as input, returns a string of the format: hh:mm:ss or mm:ss
7. `__add_zero(num)` - Accepts a number, if it is less than 10, then returns the string "0number", otherwise "number".
8. `__hide_controls()` - Hides the control block (gives the "hide" class).
9 `__show_controls()` - Shows a block of controls (removes the "hide" class), and also sets a timer, which in n-milliseconds (contained in this.hide_controls_timeout) calls the this.__hide_controls method.