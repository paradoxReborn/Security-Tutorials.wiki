# Introduction - What the heck is a hash? # 
Sometimes when you download an important file from the internet, the author or distributer will provide you with a hash of the file so that you have a way to prove that it is the correct file and that it was not corrupted during the download. Ideally, you should get the hash from a different website than where you downloaded the file. For example, if you download the file from GitHub, it's best that the author provide a separate copy of the hash on their social media page. That way there's an extra copy to compare in the unlikely event that the page you downloaded the file from was compromised by a malicious third party.

Why might you care about this? If the file you're downloading is an executable program, especially one that must run with administrator privileges, it's best to make doubly sure it's really the file you think it is. A clever hacker might replace it with one that looks VERY similar. It could have the same name, icon, and might even be exactly the same size! A good hash like SHA256 can tell the difference though, because changing the file even slightly will produce a completely different hash. Think of a hash as a unique fingerprint of a file. It's a way of telling you what unique file you've just hashed without having to look at every single bit in the file to make sure it matches the expected value. Among other things, this allows humans to see whether or not two files are identical, which is our goal.

There are times when you will not need to do this. If Windows shows you that a program is from an identified publisher, that means it has automatically checked for you, and the program is really from that publisher. This works because the publisher has attached a cryptographic "signature" to the executable file. Windows can compare the keys from this signature with a list of known ones from Microsoft. If the key is trusted, and the signature file matches the hash of the file it came with, you're good to go! If not, Windows should refuse to run the file. You only need to do your own verification for unknown publishers, since Windows can't do it for you. You can also verify things that are not Windows executable files (.exe) if you think they might carry a security risk.

# What Hashes are Never For # 
A file hash cannot and will never tell you that a file is safe. All it does is tell you that it's the file you expect it to be. It's only as trustworthy as the person who gave you the file and the hash. While a malicious third party is ruled out, the hash can't prove that the first party, the author of the file, is trustworthy. If the file's author is malicious, a hash will only tell you that you have the expected piece of malware that the author intended to serve you. You have to decide for yourself whether or not you trust that person or group - there isn't any software to determine the trustworthiness of a human.

# How to Hash a File # 
In Windows, the easiest way to hash a file without requiring additional software is by using the CertUtil on the command line. This tutorial assumes you at least know how to navigate directories in the command line.

1. Press Win+R and type in "cmd," then press enter to get a command prompt.
2. Navigate to the directory containing the file you want to hash.
3. Use the Certutil command. The syntax is `certUtil -hashfile <PATH_TO_FILE> <HASH_ALGORITHM>`
   For example, if you're hashing a file named Foo.exe with SHA256 (one of the best hash algorithms), you would type this:
   `certUtil -hashfile Foo.exe sha512` 
3.a. If the name is hard to type (lots of version numbers or gobbledegook), you can type part of it then press tab to autocomplete the rest. If it autocompletes the wrong filename, press tab repeatedly until you get the right one.
4. The command line will print out a unique hash for the file.
5. Compare the hash your command line spit out to the hash the file's author provided. If it matches, you have a genuine file.