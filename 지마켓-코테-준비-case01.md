class GmarketCT01 {
    boolean solution(String s) {
        s = s.toLowerCase();
        int pCount = 0, yCount = 0;

        for (char c : s.toCharArray()) {
            if (c == 'p') pCount++;
            else if (c == 'y') yCount++;
        }

        return pCount == yCount;
    }
}

//지마켓 코테 준비 case01