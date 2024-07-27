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