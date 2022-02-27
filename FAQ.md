# Frequently Asked Questions

<h3>Ports</h3>
<details open><summary>Show/Hide</summary>

<h5><u>What port do I use to PB3.0?</u></h5>
<table>
  <thead>
	<th>Source<br>Port</th>
	<th>Minimum<br>Version</th>
	<th>Notes</th>
  </thead>
  <tbody>
	<tr>
		<td><b>GZDooM</b></td>
		<td><b>4.5.0</b></td>
		<td><b>Use the latest version for guaranteed compatibility</b></td>
	</tr>
	<tr>
		<td>LZDooM</td>
		<td>3.88a</td>
		<td>May be discontinued at anytime. Compatibility is not guaranteed.</td>
	</tr>
	<tr>
		<td>Zandronum</td>
		<td><b>Not supported</b></td>
		<td><li>Zandronum does not support ZScript.</li> <blockquote> There are no Official versions of PB3.0 for Zandronum, nor are there plans to make one.<br>Any Zandronum pb3.0 builds are fan made and have no affiliation to the project.<br>We are not responsible for any bugs or the development of said mods</blockquote></td>
	</tr>
  </tbody>
</table>
<dl>
	<dt><h4><u>How do I play on IOS?</u></h4></dt>
	<dd><blockquote> Sadly, there currently is no known PB compatible GZDooM port for IOS</blockquote></dd>
	<dt><h4><u>How do I play on Android?</u></h4></dt>
	<dd><blockquote>You can play using <a title="Buy it here" href="https://play.google.com/store/apps/details?id=com.opentouchgaming.deltatouch&hl=en_US&gl=US">Delta Touch</a>.<Sup><b>Note:</b> We are not sponsored by or affiliated with Delta Touch or Open Touch Gaming.</Sup><br>There are currently no other PB compatible Gzdoom ports for android at the time of of writing this.</blockquote></dd>
	<dt><h4><u>Is it ok if I port it over to Zandronum?</u></h4></dt>
	<dd><blockquote>You are welcome to try, though do be respectful of our work and use proper modding etiquette.</blockquote></dd>
</dl>
</details>

<h3>Loaders and Add-ons <sup>The following section is a wip</sup></h3>
<details open><summary>Show/Hide</summary>
<!--
<table>
	<thead>
		<tr>
			<th></th>
			<th></th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td></td>
			<td></td>
		</tr>
	</tbody>
</table>
-->
<!--<h4>loaders</h4>-->
<dl>
	<dt><h4><u>What is a loader?</u></h4></dt>
	<blockquote><dd>A front end mod Loader/launcher is program that makes it easy to configure your source port of choice to run mods and add-ons</dd></blockquote>
	<dt><u>Do I really need this? Drag and drop works just fine for me.</u></dt>
	<blockquote><dd>We highly recommend one, as some mods and add-ons do not load properly. It also makes debugging issues and swapping mods in and out so much easier.</dd></blockquote>
	<dt><H4><u>I am looking for a loader. Any recommendations?</u></H4></dt>
</dl>
<h5>
Developer recommendations
</h5>
<sup><em><b>The following table of loaders are based on personal experiences, not cold hard facts. some info may not be entirely accurate.</b></em></sup>
<table>
	<thead>
		<tr>
			<th>Loader</th>
			<th>Pros</th>
			<th>Cons</th>
			<th>other notes</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>ZDL</td>
			<td><li>A popular launcher<li>Simple and Flexible</td>
			<td><li>Configs dont always work<li>Development is stale<li>No built-in library function</td>
			<td><li>there are several different stale forks, making finding the latest version confusing</li></td>
		</tr>
		<tr>
			<td>DoomRunner</td>
			<td>
				<ul>
					<li>Flexible</li>
					<li>infinite preset list</li>
					<li>highly configurable DMFLAGS and multiplayer settings</li>
				</ul>
			</td>
			<td>
				<ul>
					<li>No built-in mod library function</li>
				</ul>
			</td>
			<td>
				<ul>
					<li>similar feature set and design to zde</li>
					<ul>
						<li>Does not have a built in console output logger</li>
					</ul>
					<li>development seems to be slow but active</li>
				</ul>
			</td>
		</tr>
		<tr>
			<td>SSGL</td>
			<td><li>Modern design<li>GUI Themes</li><li>perfect for beginners</li><li>good for casual players</li></td>
			<td><li>Development is stale</li><li>Stuck in devpreview state</li><li>Not so great for veterans</li><li>not as flexible as the above</li></td>
			<td><li>works best with simple directory layouts</li><li>may be a bit confusing for anyone familiar with other loaders</li><li>loading directories and files require command-line</li></td>
		</tr>
	</tbody>
</table>
Other launchers
<table>
	<thead>
		<tr>
			<th>Not Recommended</th>
		</tr>
	<tbody>
		<tr>
			<td>DML</td>
			<td></td>
		</tr>
		<tr>
			<td>ZDE</td>
			<td><li>more game settings<li>Flexible<li>helpful for debugging<li>10 quick profile buttons</td>
			<td><li>development is stale<li>only 1 pwad directory configurable in library</td>
		</tr>
	</tbody>
</table>
</details>