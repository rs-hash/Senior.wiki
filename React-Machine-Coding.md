# 1. STAR

```jsx
import { useState } from "react";
import "./style.css";
const StarRating = ({ limit = 5, defaultRating = 2 }) => {
  const [rating, setRating] = useState(defaultRating);
  const handleRating = (e) => {
    setRating(Number(e.currentTarget.dataset.value));
  };
  return (
    <div>
      {[...new Array(limit).keys()].map((item, index) => (
        <span
          className={`star ${index < rating ? "rated" : ""}`}
          onClick={handleRating}
          data-value={index + 1}
          key={index}
        ></span>
      ))}
    </div>
  );
};

export default StarRating;


.star::before {
  content: "\2605";
  font-size: 35px;
  cursor: pointer;
}

.star.rated::before {
  content: "\2605";
  color: gold;
}


```

# SEARCH

```jsx
import { useState } from "react";

const Search = () => {
  const list = ["apple", "kiwi", "pineapple"];
  const [searchTerm, setSearchTerm] = useState("");
  const handleInputChange = (e) => {
    setSearchTerm(e.target.value);
  };

  const filteredItems = list.filter((item) =>
    item.toLowerCase().includes(searchTerm.toLowerCase())
  );
  return (
    <div>
      <input
        type="text"
        placeholder="Type to filter"
        onChange={handleInputChange}
      />
      <ul>
        {filteredItems.map((item, index) => (
          <li key={index}>{item}</li>
        ))}
      </ul>
    </div>
  );
};

export default Search;

```

## Optimized Search

```jsx
import { useState, useEffect } from "react";

const useDebounce = (value, delay) => {
  const [debouncedValue, setDebouncedValue] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(timer);
    };
  }, [value, delay]);

  return debouncedValue;
};

export default useDebounce;


import { useState, useMemo } from "react";
import useDebounce from "./useDebounce";

const Search = () => {
  const list = ["apple", "kiwi", "pineapple"];
  const [searchTerm, setSearchTerm] = useState("");
  const debouncedSearchTerm = useDebounce(searchTerm, 300);
  const handleInputChange = (e) => {
    setSearchTerm(e.target.value);
  };

  const filteredItems = useMemo(
    () =>
      list.filter((item) => {
        console.log("calling filter");
        return item.toLowerCase().includes(searchTerm.toLowerCase());
      }),
    [debouncedSearchTerm]
  );
  return (
    <div>
      <input
        type="text"
        placeholder="Type to filter"
        onChange={handleInputChange}
      />
      <ul>
        {filteredItems.map((item, index) => (
          <li key={index}>{item}</li>
        ))}
      </ul>

      <button onClick={() => console.log("done")}>Click</button>
    </div>
  );
};

export default Search;

```