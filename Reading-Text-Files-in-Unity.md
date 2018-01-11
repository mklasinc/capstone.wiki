* Unity has a [TextAsset](https://docs.unity3d.com/Manual/class-TextAsset.html?_ga=2.216977686.1298710918.1515048866-1940480733.1510132903), which allows you to read in text files as single strings. You should then implement parsing logic to use parts of the text file.

</br>
</br>

_You can produce a text file in Matlab before the beginning of the experiment. Or you just check the validity of trials in Matlab._

#### Parsing Strings in Unity
All incoming Osc messages a prefixed with a forward slash (/). That means all messages have to be split.  
Example
```c#
string msgString = Osc.OscMessageToString(message);
Debug.log (msgString); 
------------
/trial_status:end
------------
```
#### String.Split
C# String [method](https://msdn.microsoft.com/en-us/library/system.string.split(v=vs.110).aspx) to split a string
```c#
string msgString = Osc.OscMessageToString(message);
msgString = msgString.Split("/"[0])[1]; //split into array of string upon matching a "/" character
```
#### Regexp matching
Creating [regular expressions](https://msdn.microsoft.com/en-us/library/twcw2f1c(v=vs.110).aspx?cs-save-lang=1&cs-lang=csharp#code-snippet-1) in C#. Make sure you have access to the Regexp namespace.
```c#
	private void ParseTrialStatus(string msg){

		string text = "One car red car blue car";
		string pat = "end";
		Regex r = new Regex(pat, RegexOptions.IgnoreCase);
		Match m = r.Match(msg);
		Debug.Log ("trial status match is successful:" + m.Success);
	
	}
```
