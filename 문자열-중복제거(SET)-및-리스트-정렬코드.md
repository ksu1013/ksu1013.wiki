       // 날짜순으로 정렬

        List<String> sortedList = new ArrayList<>(set);
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd");

        sortedList.sort(Comparator.comparing((String link)-> {
            try {
                int start = link.indexOf('>') + 1;
                int end = link.indexOf('<', start);
                String dateStr = link.substring(start, end);
                return sdf.parse(dateStr);
            } catch (Exception e) {
                throw new RuntimeException(e);
            }
        }).reversed());  //최신순으로 정렬
        int page = 2; // 파라미터로 받을 수 있음
        int itemsPerPage = 10;
        int startIndex = (page - 1) * itemsPerPage;
        int endIndex = Math.min(startIndex + itemsPerPage, sortedList.size()); // 0~9,10~19 등으로 자르기

        if (startIndex >= sortedList.size()) {
            System.out.println("해당 페이지에 데이터가 없습니다.");
            return;
        }

        List<String> pagedList = sortedList.subList(startIndex, endIndex);

        // 출력
        for (String link : pagedList) {
            System.out.println(link);
        }