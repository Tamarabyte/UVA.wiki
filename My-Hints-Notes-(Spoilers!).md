##### [11417 - GCD](http://uva.onlinejudge.org/external/114/11417.html)    

    int gcd(int i, int j) {
        return j == 0 ? i : gcd(j, i % j);
    }  

##### [10905 - Childrens Game](http://uva.onlinejudge.org/external/109/10905.html)  

    `bool comp(string a, string b) {
    string ab = a + b;
    string ba = b + a;
    
    if (ab > ba)
        return true;
        
    return false;
    }`

##### [729 - The Hamming Distance Problem](http://uva.onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&category=24&page=show_problem&problem=670)  
    
    bitset<31> binary(number);
    

##### [10327 - FlipSort](http://uva.onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&category=24&page=show_problem&problem=1268)  
    
    // bubble sort with inversion counts
    int bubblesort(int* elements, int n) {
        int temp, flips = 0;
        
        for (int i = 0; i < n-1; ++i) {
            for (int j = 0; j < n - i - 1; ++j) {
                
                if (elements[j] <= elements[j+1])
                    continue;
                
                temp = elements[j];
                elements[j] = elements[j+1];
                elements[j+1] = temp;
                ++flips;
            }
        }
        
        return flips;
    }

##### [729 Hamming Distance Problem](http://uva.onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&category=24&page=show_problem&problem=670)  
    
    # cycles through permutations in lexical order
    # for N positions
    while(next_permutation(bits, bits+N));
    
    
##### [11491 Erasing and Winning](http://uva.onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&category=24&page=show_problem&problem=2486)  
    
    // linked list iteration to prevent deletions
    if  ((*cur) < (*next) || next == number.end()) { 
        number.erase(cur);
        // special case to handle the beginning of the list
        if (next == number.begin())
            cur = next;
        else
            cur = --next;
        ++next;
        --erase;            
    }
            
    else {
        ++cur;
        ++next;
    }
    
##### [UVa problem: 1098 - RobotsOnIce](http://uva.onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&category=24&page=show_problem&problem=3539)  

* Trick is to look at neighbours of neighbours: always take paths that have only 1 path leading out of them  
* Prune unconnected parts with BFS
* Try with meet in the middle and bitsets   
    
        for (int i = 0; i < rows; i++)
            for (int j = 0; j < cols; j++)
                seen[i][j] = false;
        
        frontier.push(make_pair(0, 1));
        seen[0][1] = true;
    
        while (frontier.size() > 0) {
            pair<int, int> current = frontier.front();
            frontier.pop();
            for (auto& neighbour : getNeighbours(current.first, current.second)) {
                int row = neighbour.first;
                int col = neighbour.second;
                if (seen[row][col]) 
                    continue;
                
                frontier.push(make_pair(row,col));
                seen[row][col] = true;
            }
        }
        
        for (int i = 0; i < rows; i++)
            for (int j = 0; j < cols; j++)
                if (!seen[i][j]) 
                    return true;
        return false; 

##### [10905 - Musical Plagiarism](http://uva.onlinejudge.org/external/118/p11837.pdf)  

    void fillKMPTable(int* kmpTable, int* snippet, int len) {
        int i = 0;
        int j = -1;
        
        kmpTable[0] = -1;
        while (i < len) {
            while (j >=0 && snippet[i] != snippet[j])
                j = kmpTable[j];
            ++j;
            ++i;
            kmpTable[i] = j;
        }
    }

    int kmpSearch(const char* word, const char* reversed, int* table, int len) {
        int i = 0;
        int j = 0;

        while (i < len) {
            while (j >= 0 && word[i] != reversed[j])
                j = table[j];
            ++i;
            ++j;
            
            if (j == len) {
                return len;
            }
        }

        return j;
    }

##### [10158 - War](http://uva.onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&category=24&page=show_problem&problem=1099)  

    struct disjoint_set {

       // array of represenatives
       int* reps;

       // root of the set containing enemies
       // all members of one country will have the same enemies
       int* enemies;

       // constructor
       disjoint_set(int size) {

          reps = new int[size];
          enemies = new int[size];

          // each element starts out represeting itself
          for (int i = 0; i < size; ++i) {
             reps[i] = i;
             // no enemies at the start
             enemies[i] = -1;
          }
       }

       //destructor
       ~disjoint_set() {
          delete[] reps;
          delete[] enemies;
       }

       int find_rep(int element) {
          int parent = reps[element];

          // if the parent is the element
          // then we've reached the root of our set
          if (parent == element) {
             return element;
          }

          // shorten the path to the root
          // by updating rep with root
          reps[element] = find_rep(parent);

          // return root
          return reps[element];
       }

       // check if two elements belong to the same set
       bool same_set(int element1, int element2) {
          int rep1 = find_rep(element1);
          int rep2 = find_rep(element2);

          if (rep1 == rep2)
             return true;

          return false;
       }

       void merge_set(int element1, int element2) {
          int rep1 = find_rep(element1);
          int rep2 = find_rep(element2);

          // if representatives are the same
          // then both elements are in the same group
          if (rep1 == rep2)
             return;

          // otherwise we have to merge

          // merge friends
          reps[rep1] = rep2;

          // merge enemies
          int enemies1 = enemies[rep1];
          int enemies2 = enemies[rep2];

          if(enemies1 == -1) {
             return;
          }
          else if (enemies2 == -1) {
             // set the enemies of rep2 to the enemies of rep1
             enemies[rep2] = enemies1;
             // link the enemies back to rep2
             enemies[enemies1] = rep2;
          }
          else {
             // link rep1's enemies to rep2's
             reps[enemies1] = enemies2;
             // link the set of enemies back to rep2
             enemies[enemies2] = rep2;
          }
       }

##### [492 - Pig Latin](http://uva.onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&category=24&page=show_problem&problem=433)  

    # get input line by line  
    while(getline(cin, line))  



