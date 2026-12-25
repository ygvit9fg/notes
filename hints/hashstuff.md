if we want to generate any wordlist , we can use ttspassgen:  
**ttspassgen --rule '[?d]{4:4:*}' <filename>**  
where:  
--*rule means according to which rule we will create our dictionary  *  
-- *"[?d]" here ?d means numbers from 0 to 9*  
-- *{4:4:*}*here first 4 - min value and last 4 - max amount of chars in one element, and * means WITH repetition*  
-- *filename - name of the file in which we will hold our words (its a dict file)*  
  
also we can take words from websites add them to our dictionary due **cewl**:  
**cewl -d 2 -w "$(pwd)/example.txt" [https://example.org](https://example.org)**  

just as example:  
cewl -d 2 -w "$(pwd)/example.txt" https://example.org - its a real command and this is an output:  
*CeWL 6.2.1 (More Fixes) Robin Wood (robin@digi.ninja) (https://digi.ninja/)*  

