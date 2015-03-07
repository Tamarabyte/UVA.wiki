##### [11417 - GCD](http://uva.onlinejudge.org/external/114/11417.html)    

    int gcd(int i, int j) {
        return j == 0 ? i : gcd(j, i % j);
    }  

##### [10905 - Childrens Game](http://uva.onlinejudge.org/external/109/10905.html)  

    bool comp(string a, string b) {
    string ab = a + b;
    string ba = b + a;
    
    if (ab > ba)
        return true;
        
    return false;
    }

##### [729 - The Hamming Distance Problem[(http://uva.onlinejudge.org/index.php?option=com_onlinejudge&Itemid=8&category=24&page=show_problem&problem=670)  
    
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
    
    bool disconnected() {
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
    }  