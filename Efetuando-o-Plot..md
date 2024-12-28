Abaixo um exemplo de um código para gerar o plot

`#Gráfico
plt.figure(figsize=(15, 6))
plt.plot(date_range, data, label='Amostra')
plt.plot(date_range[-1:], forecast.predicted_mean, label='Forecast', color='red')
plt.plot(date_range, sarima_result.fittedvalues, label='Modelo', color='green')
plt.title("Amostra & Modelo")
plt.legend()
plt.savefig('../out/result_plot.png')

print("")
`