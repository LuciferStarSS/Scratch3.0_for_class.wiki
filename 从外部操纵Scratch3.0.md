当前Scratch3.0，是从官方的Node.js版本的[scratch-www](https://github.com/LLK/scratch-www)里剥离出来的（可能存在违反授权的问题），同时，将一些不可访问的网站资源，改到了本地（图片和声音资源数据用了[scratch-asset-utils]( https://github.com/open-scratch/scratch-asset-utils)的程序）。

由于Scratch3.0本身体量十分庞大，且数据是通过webpack打包的，修改起来很不方便，所以我秉着“能不修改就不修改，能不添加就不添加”的原则，只是简单地开了几个窗口，并添加了少量的代码，一心只求能用就好。

<b>1.获取VMManager，实现对数据的控制</b>

    1.0 Scratch3.0打开后，会使用loadProject打开默认项目，所以可以从这个地方把VMManager导出来。

<pre><code>
    文件：scratch:///./~/scratch-gui/dist/scratch-gui.js?
    key: "loadProject",
    value: function loadProject() {
        var _this2 = this;
        oGUI=this;                //添加一行，导出VMManager虚拟机管理器
        return this.props.vm.loadProject(this.props.projectData).then(function ()
    ...
</code></pre>

        在得到VMManager（变量名为oGUI）后，就可实现对数据的操纵

    1.1 设置当前用户的名字：    oGUI.props.vm.runtime.ioDevices.userData._username=strCurrentUser;
    1.2 将当前项目保存到服务器：oGUI.props.vm.saveonlineProject(true);

<pre><code>
    文件：scratch:///./~/scratch-gui/dist/scratch-gui.js?
    key: "saveonlineProject",
    value: function saveonlineProject(bAutoSave) {
      var soundDescs = serializeSounds(this.runtime);
      var costumeDescs = serializeCostumes(this.runtime);
      var projectJson = this.toJSON(); // TODO want to eventually move zip creation out of here, and perhaps
      // into scratch-storage
      var zip = new JSZip(); // Put everything in a zip file
      zip.file('project.json', projectJson);
      this._addFileDescsToZip(soundDescs.concat(costumeDescs), zip);
 	  zip.generateAsync({type:"Blob",compression: "DEFLATE"}).then(function(content) {
		var file = new File([content],'SCRATCH.zip',{type: "zip"});
		var formData = new FormData();
		formData.append("SBFILE",file);
		$.ajax({
			url:bAutoSave==true?'autosaveProject.php':'saveProject.php',
			type:'POST',
			data:formData,
			processData:false,
			contentType:false,
			success:function (data) {
                            saveStatus(data);
			}
		 });
      });
    }
</code></pre>
    1.3 获取当前项目的project.json：oGUI.props.vm.toJSON();
    1.4 获取第i个角色的造型，其中0为舞台背景：oGUI.props.vm.runtime.targets[i].getCostumes();
    1.5 获取第i个角色的脚本，其中0为舞台：oGUI.props.vm.runtime.targets[1].blocks.getScripts();
        注意，从这里获取的脚本数据是零散的，不能直接用来插入到其它角色中，最好的办法是从整个项目里获取。
        请参考./editor/js/control.js中的function getSprites(ID)的定义。

    1.6 自定义空项目（没有角色，没有声音，只有一个空白背景。）:
<pre><code>
    oGUI.props.vm.loadProject({"targets":[{"isStage":true,"name":"Stage","variables":{},"lists":{},"broadcasts":{},"blocks":{},"comments":{},"currentCostume":0,"costumes":[{"assetId":"cd21514d0531fdffb22204e0ec5ed84a","name":"背景1","md5ext":"cd21514d0531fdffb22204e0ec5ed84a.svg","dataFormat":"svg","rotationCenterX":240,"rotationCenterY":180}],"sounds":[],"volume":100,"layerOrder":0,"tempo":60,"videoTransparency":50,"videoState":"on","textToSpeechLanguage":null}],"monitors":[],"extensions":[],"meta":{"semver":"3.0.0","vm":"0.2.0-prerelease.20210120142104","agent":"Mozilla/5.0 (Windows NT 6.1; WOW64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/88.0.4324.190 Safari/537.36"}});
</code></pre>

    1.7 加载默认项目：oGUI.loadProject("0");
    1.8 通过URL打开文件：oGUI.props.vm.downloadProjectId(data);
    1.9 获取舞台快照：oGUI.props.vm.renderer.requestSnapshot();
    1.10 上课期间，学生可能会沉迷于素材库中的角色而无法自拔，所以需要对添加角色造型和舞台背景的这两个操作进行适当控制。
        实际实现请参考./editor/js/control.js中的function setNewControl()的定义。

<b>2.导出Preview，实现对编辑模式的控制</b>

    平台中的项目文件，有些对学生是只能播放而不能编辑的，所以需要控制编辑器的状态。

    Preview（变量名为oVIEW）从scratch:///./src/views/preview/project-view.jsx?中导出：
<pre><code>
    var Preview = function (_React$Component) {
       _inherits(Preview, _React$Component);
       function Preview(props) {
          _classCallCheck(this, Preview);
          oVIEW=this;     //插入此行，用于导出Preview
          var _this = _possibleConstructorReturn(this, (Preview.__proto__ || Object.getPrototypeOf(Preview)).call(this, props));
</code></pre>

    切换到编辑模式oVIEW.props.setFullScreen(false);	//true为播放模式
    实际实现请参考./editor/js/control.js中的function setMode()的定义。

