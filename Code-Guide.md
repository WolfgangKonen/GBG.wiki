## Class Organization

After checking out the project, you'll have 8 folders:

* _src_: the Java source code
* _lib_: the Java libraries needed to run the game
* _test_: the Java code for JUnit tests
* _doc_: the Javadoc [_NOTE_: The _doc_ directory is not part of the GitHub distribution. It will be created as soon as a Javadoc build is issued on the source code.]
* _agents_: in directories [gameName] (and possible sub-dirs, if the game comes in different flavors, e.g. Hex) there are the stored agents. In sub-dirs _csv_ there are result files from playing games (_play*.csv_) or from multi training (_multiTrain*.csv_).
* _logs_: in directories [gameName] (and possible sub-dirs, if the game comes in different flavors, e.g. Hex) there are the stored game logs. [_NOTE_: The _logs_ directory is not part of the GitHub distribution. It will be created as soon as the first game log is created.]
* _resources_: [help files ](https://github.com/WolfgangKonen/GBG/blob/master/resources/HelpGUI-Arena-GBG.pdf) (HTM,PDF), [game rules ](https://github.com/WolfgangKonen/GBG/blob/master/resources/GameRules-GBG.pdf) (HTM,PDF), image files and [technical report](https://github.com/WolfgangKonen/GBG/blob/master/resources/TR-GBG.pdf) (PDF). In sub-dir _R_plotTools_ there are some R-scripts for visualizing the results from the files in _agents/[gameName]/csv_.

_NOTE_: _agents/2048/TDNT3-forGitHub.stub.agt.zip_ contains a sample TD-n-tuple agent stump (0.8 MB). This file is a stub, it has all parameter settings, but is not trained, because a trained agent would be too large to be stored on GitHub. After loading this agent, set _Train Games_ to 200000 or 300000, train it (approx. 3h) and save it. The saved file _.agt.zip_ will be 93 MB on disk. 

Similarly, _agents/ConnectFour/TCL-EXP-NT3-al37-lam000-6000k-epsfin0.stub.agt_ contains a stub for ConnectFour, which should be trained for 6 million episodes. The saved file will be 6 MB on disk.

The source code in _src_ is organized in 9 packages:
* _agentIO_: classes for loading and saving agents
* _controllers_: the generic AI interface (PlayAgent, AgentBase) and all the built-in AI agents
* _games_: all generic game classes and interfaces. In sub-dirs [gameName] there are the game-specific files and the game GUIs.
* _gui_: classes related to the game GUI elements
* _ludiiInterface_: classes related to an interface between [Ludii](https://ludii.games/) and GBG (beta) 
* _params_: classes Par* with parameter settings, classes *Params with the corresponding GUIs 
* _starters_: classes GBGLaunch (start the main GBG-GUI) and GBGBatch (run GBG in batch mode)
* _tools_: some auxiliary classes
* _TournamentSystem_: classes needed to run tournaments

For an in-depth description of classes and interfaces in GBG see the [technical report](https://github.com/WolfgangKonen/GBG/blob/master/resources/TR-GBG.pdf) (PDF). 
