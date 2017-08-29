sorry,i can't find the issue link,just write here.
when i try this in my online service:
ffm_data = ffm.FFMData(arr_feature, y)
predictions = model.predict(ffm_data);

then,the server's memory  coincrease continuously.the problem perhaps come from  ffm.cpp "ffm_convert_data" function.

please have a look,thank you.
