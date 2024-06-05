<details>
<summary>Data Folder</summary>
<ul>
  <li><strong>Data/</strong> - Contains all the data used for the project
    <ul>
      <li><strong>Demand/</strong> - Data related to demand modeling
        <ul>
          <li><strong>Activity_schedule/</strong> - Contains activity schedule data from SimMobility Pre-Day simulator
            <ul>
              <li>Das.csv - CSV file with detailed activity schedule with AMoD demand</li>
            </ul>
          </li>
          <li><strong>AMoD Demand Map/</strong> - Geospatial data for AMoD demand (requests origins)
            <ul>
              <li>am.gpkg - Geopackage file for AM data</li>
              <li>op.gpkg - Geopackage file for OP data</li>
              <li>pm.gpkg - Geopackage file for PM data</li>
            </ul>
          </li>
          <li><strong>Amod_schedule/</strong> - Schedule data for AMoD
            <ul>
              <li>requst_full_day.json - Full day request (6AM-9PM) data in JSON format</li>
              <li>requst_am.json - AM request data in JSON format (6AM-11AM)</li>
              <li>requst_op.json - OP request data in JSON format (11AM-4PM)</li>
              <li>requst_pm.json - PM request data in JSON format (4PM-9PM)</li>
            </ul>
          </li>
          <li><strong>Cellular Demand/</strong> - Data on cellular demand (utilized for background flow)
            <ul>
              <li>AvgDayHourlyTrips201819_1270_weekday_v1.csv - Average daily hourly trips by O-D</li>
              <li>celullar_am_table_with_tlv_model_info.csv - Average daily hourly trips by O-D with Tel Aviv Zones key</li>
            </ul>
          </li>
          <li><strong>Clustering/</strong> - Clustering data
            <ul>
              <li>delta.csv - Delta of Sum of squared values for Kmean clustering</li>
              <li>sum_of_squared.csv - Sum of squared values for K-mean clustering</li>
            </ul>
          </li>
          <li><strong>Demand_by_Time/</strong> - Demand data for Cars and AMoD categorized by time
            <ul>
              <li>Demand_by_Time.csv - CSV file with demand by time data</li>
            </ul>
          </li>
          <li><strong>External_Val_Matrixs/</strong> - External matrices for background flow
            <ul>
              <li>(30 CSV files) - Various CSV files for external matrices  by 1 hour interval</li>
            </ul>
          </li>
        </ul>
      </li>
      <li><strong>Keys/</strong> - Key data files
        <ul>
          <li>(10 CSV files) - Various key data CSV files</li>
        </ul>
      </li>
      <li><strong>Markov_decision_process/</strong> - Markov decision process models
        <ul>
          <li><strong>model_am/</strong> - AM model
            <ul>
              <li><strong>Outputs/</strong> - Model output files
                <ul>
                  <li>192_11.html - HTML file with model results</li>
                  <li>optimal_state_value.csv - CSV file with optimal state values</li>
                  <li>optimal_VI.csv - CSV file with optimal value iteration results</li>
                </ul>
              </li>
              <li><strong>Reword/</strong> - Reward data
                <ul>
                  <li>rew_df.csv - CSV file with reward data</li>
                </ul>
              </li>
              <li><strong>Shape_file/</strong> - Shape files
                <ul>
                  <li>(14 files) - shape with kmeans files used in the model</li>
                </ul>
              </li>
              <li><strong>Transitions/</strong> - Transition data
                <ul>
                  <li>trans_df.csv - CSV file with transition data</li>
                </ul>
              </li>
            </ul>
          </li>
          <li><strong>model_op/</strong> - OP model
            <ul>
              <li><strong>Outputs/</strong> - Model output files
                <ul>
                  <li>192_13.html - HTML file with model results</li>
                  <li>optimal_state_value.csv - CSV file with optimal state values</li>
                  <li>optimal_VI.csv - CSV file with optimal value iteration results</li>
                </ul>
              </li>
              <li><strong>Reword/</strong> - Reward data
                <ul>
                  <li>rew_df.csv - CSV file with reward data</li>
                </ul>
              </li>
              <li><strong>Shape_file/</strong> - Shape files
                <ul>
                  <li>(14 files) - shape with kmeans files used in the model</li>
                </ul>
              </li>
              <li><strong>Transitions/</strong> - Transition data
                <ul>
                  <li>trans_df.csv - CSV file with transition data</li>
                </ul>
              </li>
            </ul>
          </li>
          <li><strong>model_pm/</strong> - PM model
            <ul>
              <li><strong>Outputs/</strong> - Model output files
                <ul>
                  <li>optimal_state_value.csv - CSV file with optimal state values</li>
                  <li>optimal_VI.csv - CSV file with optimal value iteration results</li>
                </ul>
              </li>
              <li><strong>Reword/</strong> - Reward data
                <ul>
                  <li>rew_df.csv - CSV file with reward data</li>
                </ul>
              </li>
              <li><strong>Shape_file/</strong> - Shape files
                <ul>
                  <li>(14 files) - shape with kmeans files used in the model</li>
                </ul>
              </li>
              <li><strong>Transitions/</strong> - Transition data
                <ul>
                  <li>trans_df.csv - CSV file with transition data</li>
                </ul>
              </li>
            </ul>
          </li>
        </ul>
      </li>
      <li><strong>Network_Shape/</strong> - Network shape files
        <ul>
          <li>(45 files) - Various network shape files</li>
        </ul>
      </li>
      <li><strong>Supply/</strong> - Supply data
        <ul>
          <li>path_with_kwh_all.csv - CSV file with all path kWh energy consumption for private cars</li>
        </ul>
      </li>
    </ul>
  </li>
</ul>
</details>
